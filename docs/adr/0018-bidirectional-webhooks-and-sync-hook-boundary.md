# ADR-0018 — Bidirectional webhooks and synchronous hook boundary

- **Status:** Proposed · **Date:** 2026-12-16 (revised 2026-12-17)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §4.3 (WorkUnit, process-manager contract, no IPC inside transactions), §4.4 (egress containment), §4.7 (route registry), §6 (secret store), §7 (outbox and pg-boss)
- **Depends on:** [ADR-0003](0003-outbox-pgboss.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0008](0008-capability-grants-and-schema-role.md), [ADR-0010](0010-operator-tenant-no-bypassrls.md), [ADR-0011](0011-digest-signing-port.md)
- **Number:** Next integer after 0017.

## Context

Enterprise EdTech deployments require bidirectional integration hooks:

1. **Outbound webhooks:** delivering platform domain events (enrollments, completions, assessment submissions, user lifecycle events) to external corporate systems (HRIS such as 1C:ZUP, corporate portals, messengers, BI pipelines) with cryptographic signatures, retries, and delivery diagnostics.
2. **Inbound webhooks:** accepting signed push events from external systems (webinar platforms, HRIS triggers, chat bots, external LRS/tool callbacks) where the external caller holds no Plerni user session and must not supply an unverified `tenant_id`.
3. **Internal cross-plugin extension hooks:** deciding whether plugins may attach synchronous `before*` interceptors to another plugin's mutations (for example, checking a learning budget before enrollment or enriching an employee card).

An audit against the current kernel codebase highlighted four subtle constraints that must be honored explicitly:
- `apps/kernel/src/plugin/grants.ts` validates `http.egress:<host>` with a hostname regex that forbids underscores, so any non-hostname capability grant must be an explicit exact grant entry.
- A global `internal_egress_allowlist` would create a cross-tenant SSRF bypass in multi-tenant SaaS (Tenant B reaching Tenant A's allowlisted corporate network).
- `ADR-0011` (`secrets.sign`) returns a digest signature to the calling plugin; outbound webhook HMAC signing belongs inside the `HttpEgressPort` broker using a `signingSecretRef` so plugins never handle signing secrets or hand-assemble signatures.
- Inbound webhook registration needs an explicit grant in the closed `ADR-0008` vocabulary, durable replay deduplication, and non-disclosing error responses.

## Decision

### 1. Outbound webhooks: kernel `HttpEgressPort` (P2) + `webhooks` plugin (P3)

- Outbound webhook subscriptions, event filters, retry policies, circuit-breaker state, and delivery logs live in a first-party **`webhooks` plugin** (not in the kernel), subscribing to `visibility: public` events on the outbox log and dispatching deliveries via `pg-boss`.
- The kernel provides a brokered **`HttpEgressPort` (P2)** with fail-closed network protections:
  - **Anti-SSRF and DNS-rebinding defense:** the broker resolves DNS prior to connect, rejects loopback, RFC 1918 private ranges, RFC 3927 link-local and cloud metadata addresses, RFC 4193 IPv6 unique local addresses, RFC 6598 CGNAT addresses, IPv4-mapped IPv6 addresses, unspecified/multicast ranges, and non-allowlisted ports (default: TCP port `443` only; port `80` only via explicit operator opt-in). It pins the outbound socket directly to the validated IP and **disables HTTP redirects by default** (`redirect: 'error'`, preventing 302/307 secret/payload redirection and HMAC invalidation).
  - **Tenant-scoped on-prem internal allowlist:** an operator-managed table keyed by **`(tenant_id, cidr_or_host, allowed_ports)`** (never editable by tenant admins, never global across customer tenants) explicitly permits internal corporate targets (such as a customer's on-prem HRIS) only for that specific tenant.
  - **Grant vocabulary extension (P2 amendment to ADR-0008 & `apps/kernel/src/plugin/grants.ts`):**
    - Add **`http.egress:tenant_webhook`** as an explicit **`EXACT`** grant entry in `grants.ts` (never parsed through the `http.egress:<host>` hostname regex). Only operator-approved integration plugins may hold it, enabling outbound HTTP to tenant-configured endpoints strictly through the anti-SSRF broker. Static `http.egress:<host>` remains unchanged for fixed-host adapters.
  - **Broker-side HMAC signing and noisy-neighbor isolation:**
    - `HttpEgressPort` accepts an optional `signingSecretRef` (and dual-secret active pair during rotation) resolved inside the kernel from `SecretStore` (`secrets.use:webhook_hmac`). The broker itself computes `HMAC-SHA256(secret, timestamp || "." || rawBody)` and injects `X-Plerni-Event-Id`, `X-Plerni-Event-Type`, `X-Plerni-Timestamp`, and `X-Plerni-Signature-256`—raw secret material never leaves the kernel.
    - Delivery enforces closed HTTP method (`POST` for webhooks), bounded request timeout (5–10 s), bounded response body cap (≤ 64 KiB for webhook acks), per-tenant and per-endpoint concurrency caps, exponential backoff, a per-endpoint circuit breaker (stopping a dead endpoint from starving shared `pg-boss` workers), and a plugin-owned DLQ with admin replay.

### 2. Inbound webhooks: Kernel Inbound Webhook Ingress (P2)

- **Grant vocabulary extension (P2 amendment to ADR-0008):** add **`ingress.webhook`** as an explicit exact grant allowing a plugin to register, rotate, and revoke inbound webhook endpoints for a tenant (and request `sync_ack` mode under operator-approved timeout bounds).
- The kernel exposes one fail-closed ingress route: `POST /kernel/webhooks/in/:endpointToken` (registered in `RouteContract` with `requestBody` raw-bytes mode per [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md)).
- Endpoint registrations live in a kernel-internal machinery table `kernel.webhook_ingress` (no tenant RLS, accessed only by the ingress service identity per spec §5 and ADR-0010), storing `token_hash` (SHA-256 of a 256-bit opaque token), `tenant_id`, `plugin_id`, `operation_id`, `secret_ref`, `verify_scheme`, `max_bytes`, `mode`, and `status`.
- **Fail-closed verification and atomic ingestion pipeline:**
  1. Valkey rate limit keyed by `token_hash` and source IP (fails closed with `503 UNAVAILABLE` / `cache_unavailable` when Valkey is down).
  2. Read raw wire bytes (`rawBytes`) under a strict byte ceiling (default ≤ 1 MiB) so HMAC/Ed25519 verification hashes the exact payload.
  3. Verify authenticity against `secret_ref` in `SecretStore`: `hmac-sha256` (with ±5 min timestamp replay window), `ed25519`, or constant-time opaque bearer token.
  4. **Non-disclosing failure responses (before `withTenant`):** unknown token, invalid signature, revoked endpoint, or plugin disabled for that tenant all return one uniform **`404 NOT_FOUND`** error envelope (identical `code`, `message`, and `next_step`) without disclosing tenant existence, token validity, or plugin enablement state.
  5. **Enter `withTenant(tenant_id)` and commit durable deduplication atomically with ingestion:**
     - Deduplication uses a TTL-pruned PostgreSQL table `kernel.webhook_dedup` keyed by `(tenant_id, token_hash, delivery_id)` (not Valkey-only, so a Valkey outage cannot reopen the ±5 min replay window). For `bearer`-scheme endpoints without a sender-supplied delivery ID header, do **not** deduplicate by raw payload hash (which would silently drop legitimate repeated identical events).
     - **`async_ingest` (default, recommended):** inside **one single PostgreSQL transaction** within `withTenant(tenant_id)`, insert into `kernel.webhook_dedup` (`ON CONFLICT DO NOTHING`) **and**—only when the dedup insert inserts a new row—write the verified inbound payload to the tenant inbox/outbox or `pg-boss` job table, then return `202 Accepted` (< 50 ms). If a crash or enqueue failure occurs, both rollback together so sender retries are never lost; confirmed duplicates return an idempotent `202 Accepted` without re-enqueueing.
     - **`sync_ack` (opt-in, hard timeout ≤ 3 s):** persist a recoverable claim record (`status = 'processing'`) in `kernel.webhook_dedup` before invoking the synchronous plugin handler, transition it to `completed` on handler success, or release/mark it retryable on transient handler/timeout failure so a dropped attempt never permanently discards a valid sender retry.

### 3. Internal hooks: hard prohibition on synchronous in-transaction `before*` interceptors

- **General synchronous `before*` plugin interceptors inside `WorkUnit` transactions are forbidden.**
  - Spec §4.3 forbids IPC waits inside a broker transaction: calling a sibling plugin while holding PostgreSQL row locks over PgBouncer causes connection-pool exhaustion, cross-plugin deadlocks, and cascading latency.
  - Synchronous mutation chains break independent per-tenant enablement (`p1-kernel-design-b.md` §3.4) and create fragile implicit ordering across plugins.
- **Supported patterns for real EdTech cross-plugin scenarios:**
  1. **Cross-plugin policy / reservation (*"check budget before enrollment"*):**
     - *Primary pattern — Process Manager / Saga (spec §4.3, `p1-kernel-design-b.md` §9.5):* commit the aggregate in an honest intermediate state (`pending_budget_approval`), emit `courses.enrollment.requested`, let `budgets` reserve funds idempotently, and transition to `active` or `cancelled` on `budgets.posting.recorded` / `rejected`.
     - *UX fast-fail option — Pre-Tx Policy Port:* when immediate UI feedback is needed before opening a `WorkUnit`, the owning plugin declares `optionalRequires` on a read-only public query port (e.g., `budgets.budget.precheck`), invokes it **before** starting the `WorkUnit` transaction under a strict timeout (≤ 300 ms) with an explicit manifest fallback (`onUnavailable: 'fail_closed' | 'allow_pending'`), and still commits final reservation via the Saga.
  2. **Cross-plugin UI / profile enrichment (*"display sibling plugin data on a user card"*):**
     - Solved via independent UI widget slots / Bounded BDUI composition ([ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md)) or CQRS read-models fed by outbox events.

## Consequences

- External integrations gain symmetric inbound and outbound webhook rails without putting domain integration logic into the kernel.
- Multi-tenant SSRF via shared internal allowlists is structurally impossible because every internal allowlist rule binds to `(tenant_id, cidr_or_host, allowed_ports)`.
- Webhook secrets stay inside `SecretStore` for both directions; plugins never receive raw signing keys.
- `WorkUnit` transactions stay short, deterministic, and safe under PgBouncer transaction mode regardless of how many plugins are installed.

## Flip conditions

- If a measured, non-negotiable integration protocol requires a custom signature scheme not covered by `hmac-sha256` / `ed25519` / constant-time bearer, extend the closed `verify_scheme` enum by ADR rather than bypassing kernel verification.
- Re-evaluating synchronous in-transaction hooks requires proving bounded pool usage and deadlock freedom under PgBouncer with two failing sibling plugins; until proven, the prohibition stands.

## Sources

Retrieved 2026-12-16 and verified 2026-12-17.

- IETF RFC 1918 (private IPv4), RFC 3927 (IPv4 link-local), RFC 4193 (IPv6 ULA), RFC 6598 (shared address space / CGNAT).
- `apps/kernel/src/plugin/grants.ts` (current `EXACT` and `HOST` regex validation rules).
- [ADR-0003](0003-outbox-pgboss.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0008](0008-capability-grants-and-schema-role.md), [ADR-0010](0010-operator-tenant-no-bypassrls.md), [ADR-0011](0011-digest-signing-port.md), [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md).
