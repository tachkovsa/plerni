# ADR-0020 — Enterprise scale (10K–1M employees), PostgreSQL 16+ compatibility, read replicas, and InfoSec seams

- **Status:** Proposed · **Date:** 2026-12-17
- **Issues:** [#111](https://github.com/tachkovsa/plerni/issues/111)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariant 10 (CIS-first, global-ready), §3 (kernel purity), §4.3 (DbPort, WorkUnit), §4.4 (runner topology), §5 (PostgreSQL 16+, RLS, pooling), §6 (Directory & AuthZ), §7 (outbox, pg-boss, capacity C), §11 (audit evidence, observability)
- **Design:** [`../plans/p1-kernel-design-b.md`](../plans/p1-kernel-design-b.md) §5.3, §9.2, §9.7, tasks K6, K7, K8, K11
- **Depends on:** [ADR-0002](0002-orm-data-layer.md), [ADR-0003](0003-outbox-pgboss.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0006](0006-ipc-flow-control.md), [ADR-0007](0007-pooled-contamination-recovery.md), [ADR-0011](0011-digest-signing-port.md), [ADR-0015](0015-object-storage-prefix.md), [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md)
- **Number:** Next integer after 0019.

## Context

Plerni targets organizations ranging from ~10,000 employees (mid-enterprise) to 100,000–1,000,000 employees inside a single enterprise tenant (large CIS and global corporations subject to strict InfoSec audits, FSTEC/152-FZ compliance, SIEM integration, and Postgres Pro / Pangolin deployments).

While the chosen stack (TypeScript/Node.js, Hono, PostgreSQL 16+, PgBouncer, Valkey, S3, React/Ant Design) scales cleanly across this range, an architectural stress test of the current P1/P2 design identified six concrete bottlenecks that are cheap to prevent before implementing `K6`, `K7`, `K8`, and P2, but expensive to retrofit later:

1. **Single-head audit chain serialization (`K8`):** a single `prev_hash -> next_hash` head row per tenant serializes every mutating transaction in a 100K–1M tenant into a single-threaded queue (~50–100 TPS ceiling). Conversely, dropping in-transaction chaining in favor of async-only Merkle trees over `nextval` would make silent row deletion inside the 10 s window indistinguishable from a rolled-back `nextval` gap.
2. **Transitive `reports_to` hierarchy (`K6`, `K7`):** recursive CTEs fail at 80K-person subtrees (7+ levels), while `ltree` is outside the spec §4.6 extension allowlist and breaks on matrix/DAG reporting lines.
3. **Read replicas & PostgreSQL 16+ compatibility (`spec §5`):** spec §5 previously declared read replicas incompatible with `SET LOCAL` pinning, yet PostgreSQL 16+ streaming replicas natively support `BEGIN TRANSACTION READ ONLY; SELECT set_config('plerni.tenant_id', ..., true);`. However, naive reuse of `apps/kernel/src/db/terminate.ts` (single primary `rootDsn`) on a replica would target a PID on the wrong server, and `requireSession` (`slideIdle` UPDATE) fails on read-only replicas. Meanwhile, CIS enterprise deployments frequently run PostgreSQL 16/17-based distributions (Postgres Pro 16/17, Pangolin 7+); `apps/kernel/src/plugin/role.ts` already relies on PostgreSQL 16's `WITH INHERIT FALSE, SET TRUE`, and `apps/kernel/src/schema/kernel-internal.ts:53` has a latent partitioning bug (`acldefault(c.relkind, c.relowner)` misinterprets `relkind = 'p'` as `PARAMETER` instead of a table).
4. **Mass enrollments (100K–1M) & 10 s outbox horizon:** expanding a 1M-member group inside one `WorkUnit` violates `ADR-0006` frame caps and WAL budgets; blocking `kernel.tenants` row locks must never be used for domain aggregates.
5. **Horizontal `plugin-runner` scaling (`M` replicas):** a single `plugin-runner` process per plugin bottlenecks on one Node event loop under 1M-user peaks, and a single mux socket behind L4 TCP load balancing pins an entire runner to one kernel replica.
6. **Enterprise CIS InfoSec expectations:** real-time SIEM export, malware scanning on uploads (`StorageGateway` `K11`), table partitioning without RLS bypass on child partitions, and OLAP/search plugin extensibility (ClickHouse / OpenSearch).

## Decision

### 1. Sharded per-tenant audit chain + signed Merkle checkpoints (`K8`)

- Replace the single linear head per tenant with a **fixed `S = 64` sharded per-tenant linear chain** (`kernel.audit_chain_head (tenant_id, shard_id)` with `PRIMARY KEY (tenant_id, shard_id)`), used uniformly for all tenants so every test exercises the production scale path.
- Shard selection uses uniform transaction hashing (`hashtext(pg_current_xact_id()::text) & 63`, never `actor_id` so bulk admin imports do not serialize on one shard).
- **Anti-deadlock lock order:** updating `kernel.audit_chain_head` and inserting `kernel.audit_record` execute as the **final statement of the transaction immediately before `COMMIT`**, holding the shard row lock for < 1 ms (> 20,000 audited TPS per tenant) while preserving atomic commit-time tamper evidence with zero `nextval`-gap ambiguity.
- A background checkpoint worker periodically (e.g., every 60 s or N entries per tenant) computes a Merkle root over committed `(shard_id, prev_seq .. safe_head_seq)` ranges across all 64 shards, stores a signed `kernel.audit_merkle_checkpoint` (signed via `SecretStore`, `ADR-0011`), and exports checkpoints to customer-controlled external WORM / SIEM sinks, enabling safe archival of older monthly audit partitions to S3 Object Lock.

### 2. Generic data-driven DAG closure table for Directory hierarchies (`K6`, `K7`)

- Keep the kernel completely domain-neutral (zero org-chart nouns): extend `kernel.directory_edge_type` with structural attributes only:
  - `is_transitive boolean NOT NULL DEFAULT false`
  - `is_acyclic boolean NOT NULL DEFAULT true`
  - `max_depth smallint NOT NULL DEFAULT 32`
  - `max_parents smallint` (`1` for strict trees, `NULL` for matrix DAGs).
- Plugins or tenant admins register edges such as `reports_to` as data with `is_transitive = true, is_acyclic = true`.
- Maintain a tenant-domain table `kernel.directory_edge_closure` (`tenant_id NOT NULL`, `ENABLE + FORCE RLS`, canonical policy, `PRIMARY KEY (tenant_id, id)` or composite key, `UNIQUE (tenant_id, edge_type, ancestor_id, descendant_id)`, and covering reverse index `(tenant_id, edge_type, descendant_id, ancestor_id)` with `min_depth` and `path_count`).
- `directory.write_edge` on a transitive type acquires transaction-scoped `pg_advisory_xact_lock(hashtext('plerni_dir_edge'), hashtext(tenant_id || ':' || edge_type))` (PgBouncer transaction-mode safe), rejects cycles (`ancestor = descendant` or reverse path) and depth/parent violations, and maintains `closure` set-based in the same transaction when `|Anc| × |Desc| <= 2,000`.
- For large reorgs (`> 2,000` closure pairs), **revocations execute synchronously** (range-delete old ancestor pairs immediately so stale access never lingers), while new ancestor grants run via a chunked `pg-boss` job with an explicit `sync_pending` flag.
- `DbPort` AuthZ predicate injection emits correlated `EXISTS (SELECT 1 FROM kernel.directory_edge_closure c WHERE ...)` rather than `IN (...)` arrays or `MATERIALIZED` CTEs, letting the planner pick Index Nested Loop (10 reports) vs Index-Only / Hash Semi-Join (80K reports).

### 3. Read replicas with per-replica hygiene and verified PostgreSQL 16+ floor

- **Amend spec §5 on read replicas:** PostgreSQL 16+ streaming read replicas are supported for explicitly declared `ReportQuery`, `SearchProvider`, and heavy read endpoints using `BEGIN TRANSACTION READ ONLY; SELECT set_config('plerni.tenant_id', ..., true);`.
- **Per-replica pool & contamination isolation:** introduce `withReadReplicaTenant(replicaShard, ...)` where **each replica endpoint is registered as its own shard** holding its own `(pooledDsn, directAdminDsn)` and `discardPoolerSessions` handle—never routing a replica's `pg_backend_pid()` to the Primary's `terminateBackendByPid`.
- **Auth, authorization-fenced replica routing, and RYOW discipline:**
  - Authentication, session `last_seen_at` sliding updates, `WorkUnit` mutations, outbox, and audit always execute on the **Primary**.
  - **Authorization replay fencing (closing stale-revocation reads):** every primary transaction that mutates authorization state (directory closure edge removal/addition, group membership, role/grant change, or package disablement) bumps a tenant-scoped monotonic watermark (`kernel.tenant_authz_watermark (tenant_id, authz_epoch, authz_lsn)` recording the commit `pg_current_wal_lsn()` / `authz_epoch`). Before serving any authorization-dependent query on a read replica, the query router reads the tenant's required `authz_lsn` / `authz_epoch` (from Primary or a fail-closed short cache that falls back to Primary on miss or Valkey outage) and verifies `pg_last_wal_replay_lsn() >= required_authz_lsn` (or `replica.authz_epoch >= required_authz_epoch`) on that replica. If the replica has not yet replayed past the latest authorization change, the router **falls back to the Primary**—preventing revoked edges or roles from remaining visible to any affected user on a lagging replica.
  - For non-authorization user mutations, set a short Valkey read-your-own-writes marker `t:<tenantId>:u:<userId>:primary_until` (TTL 3–5 s; fallback to Primary if Valkey is unavailable) and fall back once to Primary on SQLSTATE `40001` (`conflict with recovery`).
- **Hard PostgreSQL 16+ compatibility floor:** PostgreSQL 16+ (including Postgres Pro 16/17 and Pangolin 7+) is the supported baseline; PostgreSQL 15-based engines (e.g., Pangolin 6.x) are explicitly unsupported due to PostgreSQL 16's `WITH INHERIT FALSE, SET TRUE` role semantics (`apps/kernel/src/plugin/role.ts`). CI (`#108`) runs a **`postgres:16` + `postgres:18` matrix** to verify SQL syntax, `CANONICAL_PREDICATE` deparsing, and PgBouncer hygiene continuously.

### 4. Mass enrollment pattern, outbox horizon boundary, and table partitioning

- **Mass group enrollments (100K–1M):** plugins (`courses`, `announcements`) must not expand large groups synchronously inside one `WorkUnit`. Instead, the `WorkUnit` writes one campaign/assignment rule (`status = 'expanding'`) and enqueues chunked `pg-boss` keyset jobs (1,000–5,000 users/batch, idempotent `ON CONFLICT DO NOTHING`, emitting batch events rather than flooding `kernel.outbox` with 1M single rows). End-user queries combine direct enrollment rows with active group assignment rules for instant read visibility (lazy on-demand materialization on open).
- **Outbox 10 s horizon boundary:** keep the 10 s lagging horizon on ordered `kernel.outbox` (until Kafka CDC triggers per `D10`). Interactive fast-path workflows do not block on the 10 s relay: `kernel.job_dispatch` already dispatches without waiting for the horizon (`job-handoff.ts`), and real-time UI updates use post-commit Valkey Pub/Sub / SSE.
- **Declarative partitioning rules (PG 16+):**
  - Partition `kernel.outbox` strictly by **`RANGE (seq)`** (preserving `PRIMARY KEY (seq)` and `kernel.job_dispatch(seq) REFERENCES kernel.outbox(seq)`). Because PostgreSQL `DETACH PARTITION` does not trigger `ON DELETE CASCADE`, retention must first delete `status = 'dispatched'` rows in `kernel.job_dispatch` belonging to the partition range, verify zero pending references remain, and then run `ALTER TABLE kernel.outbox DETACH PARTITION ... CONCURRENTLY` followed by `DROP TABLE`.
  - Partition `kernel.audit_record`, `kernel.auth_audit`, and high-volume plugin event tables by **`RANGE (created_at)`** monthly with `PRIMARY KEY (tenant_id, id, created_at)`. Because `kernel.audit_record` (`0002_tenant_registry.sql`) and `kernel.auth_audit` (`0005_local_identity.sql`) were initially created non-partitioned with `PRIMARY KEY (tenant_id, id)`, transitioning them to partitioned tables uses an explicit expand-contract migration (new partitioned table + dual-write/backfill + cutover under `K8`/pre-P2 migration approval).
  - Fix `apps/kernel/src/schema/kernel-internal.ts` (`acldefault`: map `relkind = 'p'` to `'r'::"char"`) and extend `apps/kernel/src/schema/tenant-table.ts` (`inspectTenantTable`) to permit `(tenant_id, id, <partition_key>)` primary keys on `relkind = 'p'` **and verify that plugin runtime roles have zero direct privileges on child partitions** (or that every child partition independently enforces `ENABLE + FORCE RLS` and the canonical policy, preventing PostgreSQL child-partition RLS bypass).

### 5. Horizontal `plugin-runner` scaling (`M` replicas)

- `plugin-runner` scales horizontally to `M` replicas behind headless service discovery.
- Each `plugin-runner` replica maintains dedicated mTLS mux channels to active kernel replicas (or kernel-initiated mTLS pools with least-inflight routing, ensuring port callbacks return to the originating kernel replica's fencing lease). [ADR-0006](0006-ipc-flow-control.md)'s global memory bound `B_g` explicitly accounts for `K_max` simultaneous kernel-replica channels (`K_max × (K_mux_in + K_mux_out + C)`) with a hard cap.
- Plugins are strictly stateless across runner replicas (no authoritative in-memory caches, local disk state, or in-process cron timers; cron runs exclusively via manifest + `pg-boss`).
- Rolling upgrades track per-runner `(plugin_version, state: 'ready' | 'draining')`, shifting new traffic at `activationRevision` cutover while draining in-flight WorkUnits and jobs on previous runner pods. Direct unpooled DB connections stay bounded per kernel pod (`1 LISTEN + 1 heartbeat + 1 admin-terminate` pool).

### 6. Enterprise CIS InfoSec and OLAP/Search seams (without kernel bloat)

1. **Real-time SIEM export:** the kernel stays free of CEF/LEEF/Syslog formatting and exposes a cursor-based, operator-scoped read-only **Audit Stream Port** (`kernel.audit.stream.read`, covering `audit_record`, `auth_audit`, and hygiene/revocation alerts without secrets). Syslog/mTLS RFC 5424 ships as an operator sidecar/forwarder; HTTP/JSON SIEMs (Splunk HEC, KUMA, MaxPatrol HTTP API) can also run as a `siem_exporter` plugin holding an explicit operator-approved exact grant **`audit.stream.read`** (added to the closed `ADR-0008` vocabulary in P2; obeys `ADR-0010` via per-tenant fan-out transactions with zero `BYPASSRLS`) over `HttpEgressPort`. SIEM outages never block OLTP commits (lag alarm + optional strict-compliance alert).
2. **AV / malware scanning seam in `StorageGateway` (`K11` / `ADR-0015`):**
   - Backward-compatible optional `avScanMode: 'disabled' | 'sync_small' | 'async_quarantine'`.
   - When scanning is enabled, `putObject` writes to an **immutable per-upload quarantine key** **`q/<tenant-uuid>/p/<plugin-id>/<upload-id>`** (where `upload_id` is a fresh UUIDv7 per upload attempt, never reusing the mutable `<relative-key>`) and inserts a row in `kernel.storage_object_scan (upload_id, tenant_id, plugin_id, relative_key, quarantine_key, source_etag, source_version_id, sha256, status: 'pending' | 'scanning' | 'clean' | 'infected' | 'failed', engine_version)`.
   - `getObject` **never reads `q/`** (reads `t/` only; returns `UNAVAILABLE` with `reason: 'quarantined'`—added to `ERROR_REASONS` in `@plerni/contracts` by a dedicated contract PR per [ADR-0014](0014-error-envelope.md)—or `NOT_FOUND` until clean).
   - An isolated scanner worker claims a single `upload_id` (`WHERE upload_id = :id AND status = 'pending'`), streams strictly that immutable quarantine object (`source_etag` / `source_version_id`) through ICAP (RFC 3507) / ClamAV `INSTREAM` / enterprise scan engines with strict archive/zip-bomb ceilings (recursion depth and max extracted bytes), verifies the scanned SHA-256 against the recorded upload, and promotes clean bytes via version/ETag-fenced `CopyObject(q/.../<upload-id> [IfMatch: source_etag / VersionId] -> t/.../<relative-key>)`. Promotion transitions `kernel.storage_object_scan` conditionally (`WHERE upload_id = :id AND status = 'scanning' AND sha256 = :scanned_sha256`, verifying no newer clean `upload_id` superseded `<relative-key>`) before issuing `DeleteObject(q/.../<upload-id>)`, then emits `kernel.storage.scan_passed` or `kernel.storage.scan_rejected` + security audit on infection. Concurrent replacements receive a new `upload_id` and cannot overwrite an in-flight scan or bypass quarantine.
3. **ClickHouse OLAP & OpenSearch/Qdrant plugins:** attach purely as outbox subscribers via `HttpEgressPort` (tenant-scoped `internal_egress_allowlist`, ADR-0018). Because external stores lack PostgreSQL RLS, such plugins must inject `tenant_id = ctx.tenantId` + ACL predicates on every query and pass the `kernel.tenant.erased` erasure-and-search-negative test (spec §5).

## Consequences

- Single-tenant scale from 10K to 1M employees uses the same core stack without rewriting `K6`, `K7`, `K8`, `K11`, or `K13`.
- PostgreSQL 16+ (including Postgres Pro 16/17 and Pangolin 7+) becomes a CI-verified guarantee rather than an untested assumption.
- All InfoSec and analytics integrations (SIEM, ICAP AV, ClickHouse, OpenSearch) attach via explicit kernel seams and plugins without leaking domain or vendor nouns into `apps/kernel/src/`.

## Flip conditions

- If measured capacity C (`spec §7`, `D10`) crosses 50% sustained load on PostgreSQL outbox/primary writes in a 1M-user deployment, execute the already-planned Debezium CDC → Kafka transition (and tenant-to-cell placement annex if foreground OLTP saturates).
- If a future PostgreSQL major changes `pg_get_expr` canonical RLS deparsing or `GUC_REPORT` behavior, update `tenant-table.ts` and `hygiene.ts` against the CI version matrix rather than relaxing fail-closed checks.

## Sources

Verified against the repository on 2026-12-17.

- `apps/kernel/sql/0001_kernel_schema.sql` .. `0011_service_principals.sql` (verified free of PostgreSQL 18-only SQL syntax).
- `apps/kernel/src/plugin/role.ts:25` (`WITH INHERIT FALSE, SET TRUE` — PostgreSQL 16+ feature).
- `apps/kernel/src/schema/kernel-internal.ts:53` (`acldefault(c.relkind, c.relowner)` partitioning defect) and `apps/kernel/src/schema/tenant-table.ts:113` (PK inspection rule).
- `apps/kernel/src/db/terminate.ts` and `apps/kernel/src/identity/session.ts:134` (read-replica contamination and `slideIdle` constraints).
- PostgreSQL 16/18 documentation: `BEGIN TRANSACTION READ ONLY`, `set_config`, `pg_advisory_xact_lock`, declarative partitioning, `acldefault`.
- IETF RFC 3507 (ICAP), RFC 5424 (Syslog).
- [ADR-0002](0002-orm-data-layer.md), [ADR-0003](0003-outbox-pgboss.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0006](0006-ipc-flow-control.md), [ADR-0007](0007-pooled-contamination-recovery.md), [ADR-0011](0011-digest-signing-port.md), [ADR-0015](0015-object-storage-prefix.md), [ADR-0018](0018-bidirectional-webhooks-and-sync-hook-boundary.md), [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md).
