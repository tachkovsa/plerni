# ADR-0019 — P1 foundation alignment: Hono transport, unified auth, Kysely drift enforcement, kernel CI, and P2 supervisor posture

- **Status:** Proposed · **Date:** 2026-12-16 (revised 2026-12-17)
- **Issues:** [#107](https://github.com/tachkovsa/plerni/issues/107), [#108](https://github.com/tachkovsa/plerni/issues/108), [#109](https://github.com/tachkovsa/plerni/issues/109), [#110](https://github.com/tachkovsa/plerni/issues/110)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §3 (Hono behind Web-standard boundary), §5 (Kysely + codegen), §10 (single contract registry), §12 (fail-closed CI), §14 (dependency freshness)
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R1.1, R2.2
- **Depends on:** [ADR-0002](0002-orm-data-layer.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0006](0006-ipc-flow-control.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0014](0014-error-envelope.md)
- **Number:** Next integer after 0018.

## Context

An audit of `dev` at commit `a6425ce` (after 11 of 31 P1 tasks landed) identified four concrete foundation gaps between accepted records and the implemented kernel codebase:

1. **Inconsistent Bearer authentication, missing tenant bootstrap, and ad-hoc HTTP router (#107):**
   - `apps/kernel/package.json` does not yet include `hono`. `apps/kernel/src/transport/kernel-request.ts` dispatches routes via exact `candidate.path === url.pathname` matching, lacks path parameters, query parameters, cookies/AsyncLocalStorage, raw-byte bodies, and SSE support.
   - `kernel.service_principal.*` bypasses `resolveCaller` and parses `Authorization: Bearer <64-hex>` as a human administrator session, whereas `resolveCaller` parses the same header as a service principal credential and takes `tenantId` from test-injected `ctx.session?.tenantId`.
   - Because `kernel.service_credential` and `kernel.session` enforce `FORCE ROW LEVEL SECURITY` (`0005_local_identity.sql`, `0011_service_principals.sql`), real HTTP authentication without `ctx.session` needs an explicit, fail-closed way to resolve `tenant_id` before entering `withTenant`.
   - `ServicePrincipalCredential.credential` is currently frozen in `packages/contracts/openapi/kernel.openapi.json` as `^[0-9a-f]{64}$`, so any credential-format change must follow `R2.2` breaking-change rules explicitly.
2. **Kernel tests and typecheck absent from CI (#108):** `.github/workflows/p0-gates.yml` runs `@plerni/contracts test` and the P0 gate scripts, but never executes `@plerni/kernel typecheck` or the 18 kernel test suites—which require the `tools/harness/docker-compose.yml` stack (PostgreSQL + PgBouncer), the second `pgbouncer-zero` container used by `test/job-pool.ts`, and `moto==5.2.5` used by `test/storage-s3.test.ts`.
3. **Kysely codegen and builder drift (#109):** [ADR-0002](0002-orm-data-layer.md) selected Kysely so `kysely-codegen` derives `Database` from live SQL migrations and turns schema drift into a compile error. Currently `apps/kernel/src/db/database.ts` is hand-maintained, `kysely-codegen` is not wired into `@plerni/kernel` or CI, and all queries in `apps/kernel/src/` use untyped `sql<Row>` templates (zero query-builder calls).
4. **Dependency freshness & ADR flip gates (#110):** routine minors/patches have drifted past spec §14's 30-day window, and major lines (Node 26 Lithium Active LTS, TypeScript 7, pnpm 12, Hono 5) require explicit decisions—while honoring [ADR-0002](0002-orm-data-layer.md) (moving `kysely` requires an `A1–A3` rerun; `TypeScript` major requires an `A5` benchmark rerun) and [ADR-0006](0006-ipc-flow-control.md) (Node major requires a `B1–B6` IPC harness rerun).

Plerni prioritizes a thoroughly verified foundation over rushing an early pilot. These gaps are closed before continuing the remaining P1 tasks, and `ADR-0006`'s Linux production supervisor guarantees are retained intact.

## Decision

1. **Adopt Hono behind `handleKernelRequest` and unify authentication (#107).**
   - **Clarification to [ADR-0014](0014-error-envelope.md) Consequences:** `handleKernelRequest(request: Request, ctx): Promise<Response>` remains the exported Web-standard handler boundary; internally it delegates to a `Hono` app (`hono.fetch(request)`) isolated strictly inside `apps/kernel/src/transport/` (lint-enforced per spec §3 / D09).
   - **Unambiguous caller & tenant resolution (no `Bearer` collision, works for Browser + Headless API-only `K22`):**
     - Remove the special-case `kernel.service_principal.*` early branch from `kernel-request.ts`. Every route passes through one Hono authentication middleware producing `{ callerKind: 'human_session' | 'service_principal', tenantId, actorId, sessionKind?, grants }`.
     - **Human sessions:** browser clients authenticate via an `HttpOnly; SameSite=Lax; Secure` session cookie (`__Host-plerni_session`, managed via explicit `AsyncLocalStorage` cookie context per spec §3; non-localhost browser deployments—including air-gap appliances—terminate TLS at the reverse proxy/ingress or use a local dev certificate so `Secure` cookies work consistently); headless API-only / CLI workflows (`K22`) authenticate via the dedicated header `X-Plerni-Session: <token>` paired with `X-Plerni-Tenant-Id: <tenant-uuid>` (or tenant resolved via a kernel-internal lookup index `kernel.session_lookup(token_hash -> tenant_id)` with no RLS, matching ADR-0010, so `withTenant` can be entered fail-closed without trusting client-supplied headers for isolation—client `X-Plerni-Tenant-Id`, if supplied, must match the lookup row).
     - **Service principals:** authenticate exclusively via `Authorization: Bearer <credential>`. Keep the frozen 64-hex credential format (with a kernel-internal `kernel.principal_credential_lookup(token_hash -> tenant_id)` table before `withTenant`) so `kernel.openapi.json` stays non-breaking under `R2.2`—or, if a prefixed format (`plerni_sp_...`) is later adopted, explicitly bump `KERNEL_API_VERSION` major per `R2.2`.
     - Enforce [ADR-0013](0013-p1-human-commit-boundary.md) uniformly in the middleware: `callerKind === 'service_principal'` on any `sensitive` or `destructive` route returns `403 FORBIDDEN`.
   - **Extend `RouteContract` (`packages/contracts`):**
     - Add optional `params` and `query` Zod schemas, `requestBodyKind` (`'json' | 'raw'`, with `maxBytes` for inbound webhook ingress per [ADR-0018](0018-bidirectional-webhooks-and-sync-hook-boundary.md)), `mcp` (`'read' | 'write_routine' | 'propose' | false`, aligning with spec §8 where routine delegated writes are audited while sensitive/destructive writes go through proposals), and `responseKind` (`'json' | 'sse' | 'stream'`).
     - Update `openapi.ts` (`sse` → `text/event-stream`, `stream` → declared media type / `application/octet-stream`, path/query parameters emitted) and `breaking.ts` (detect breaking changes in `params`, `query`, `mediaType`, and `mcp` exposure).

2. **Run `@plerni/kernel` typecheck and all 18 test suites in CI (#108).**
   - Add a blocking CI job in `.github/workflows/` that starts `tools/harness/docker-compose.yml` (plus the `pgbouncer-zero` transaction-mode container and pinned `moto==5.2.5` for S3 gateway tests), runs `pnpm --filter @plerni/kernel typecheck`, and executes the full `@plerni/kernel` test suite on every PR and push to `dev`.
   - Pair this with a **`postgres:16` compatibility matrix** (per [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md)) so PostgreSQL 16+ compatibility is continuously proven, not assumed.

3. **Enforce `ADR-0002` mechanically in `@plerni/kernel` (#109).**
   - Add `kysely-codegen` to `@plerni/kernel` and wire a fail-closed CI drift check against a freshly migrated kernel database using `--default-schema=kernel --include-pattern="kernel.*"` (strictly excluding `pgboss.*` and `plugin_*.*` schemas, with deterministic `bigint`→`string` mapping matching `apps/kernel/src/db/database.ts`).
   - Use Kysely's typed query builder (`selectFrom`, `insertInto`, `updateTable`, `deleteFrom`) for standard kernel DML/queries so schema drift breaks `tsc --noEmit`. Reserve raw `sql` tagged templates strictly for PostgreSQL-specific operations without builder equivalents (`SET LOCAL`, `pg_terminate_backend`, `make_interval`, advisory locks, DDL, and catalog introspection).

4. **Retain `ADR-0006` production supervisor guarantees in P2.**
   - Do not downgrade [ADR-0006](0006-ipc-flow-control.md) flow control or Linux process confinement on the production Linux substrate.
   - Pair the Linux production supervisor with an explicitly documented local Linux/Docker development workflow (and honest dev-mode documentation per spec §4.4) so macOS contributors can develop and test cleanly without weakening production isolation or backpressure guarantees.

5. **Execute dependency freshness strictly honoring ADR flip conditions (#110).**
   - **Batch 1 (routine aged ≥ 7 d minors/patches, excluding `kysely`):** `turbo`, `@aws-sdk/client-s3`, `@noble/hashes`, `pg-boss`, `@types/node`, `@napi-rs/canvas` in one tested PR with `license-audit` and full kernel CI green.
   - **Dedicated `kysely` PR (`0.29.6` → `0.29.9`):** must re-run Spike A (`A1–A3`) per [ADR-0002](0002-orm-data-layer.md) and confirm no Kysely `Migrator` session-lock usage enters kernel paths.
   - **Dedicated major upgrade PRs (spec §14):**
     - **Node 26 Active LTS (`.nvmrc`):** must re-run [ADR-0006](0006-ipc-flow-control.md) IPC harness (`B1–B6`, verifying N-API native modules and libuv `onread` under Node 26) alongside full kernel CI.
     - **TypeScript 7.0.2:** adopted per [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md) (paired with fast native linting instead of legacy `typescript-eslint` bridges); must re-run the `A5` typecheck-RSS benchmark per [ADR-0002](0002-orm-data-layer.md).
     - **pnpm 12.x** and **Hono 5.x vs 4.13.x** (evaluated during #107).
   - Refresh [ADR-0005](0005-ui-kit-token-compiler.md) scaffold pins (`antd`, `lucide-react`, `vite`) when scaffolding `apps/shell` in `K21`.

## Consequences

- Every subsequent P1 task (`K4`, `K6–K9`, `K15–K16`, `K18`, `K20–K30`) builds on a single authenticated Hono transport, unambiguous tenant resolution under `FORCE RLS`, extended OpenAPI/MCP contracts, real CI coverage on PG 16 + PG 18, and compile-time Kysely drift checks.
- No accepted ADR flip condition (`ADR-0002` `A1–A3`/`A5`, `ADR-0006` `B1–B6`, `R2.2` OpenAPI breaking rules) is bypassed during upgrades.

## Flip conditions

- If a major upgrade (TypeScript 7, Node 26, or Hono 5) breaks an essential pinned dependency (`kysely`, `zod`, `@asteasolutions/zod-to-openapi`, or Spike B N-API modules), record the incompatibility and an expiring exception date in issue #110 (spec §14) rather than bypassing typecheck or tests.
- If `kysely-codegen` cannot represent a valid PostgreSQL 16+ kernel column type without manual patching, record the exact column mapping rule in a follow-up note to ADR-0002 rather than disabling the drift gate.

## Sources

Retrieved 2026-12-16 and verified 2026-12-17.

- npm registry release timestamps and `dist-tags` for `hono` (`5.0.0` aged 2026-12-08, `4.13.27` latest-4), `typescript` (`7.0.2`), `pnpm` (`12.28.0`), `turbo` (`2.11.14`), `kysely` (`0.29.9`), `pg-boss` (`12.41.0`), `antd` (`6.7.3`), `lucide-react` (`1.89.0`), `vite` (`8.4.2`).
- Node.js release index (<https://nodejs.org/dist/index.json>): `v26.15.0` (Lithium Active LTS, 2026-12-07) and `v24.24.0` (Krypton LTS, 2026-12-07).
- Repository files verified: `apps/kernel/src/transport/kernel-request.ts`, `apps/kernel/src/transport/principal-request.ts`, `apps/kernel/sql/0011_service_principals.sql`, `apps/kernel/test/storage-s3.test.ts` (`moto==5.2.5`), `apps/kernel/test/job-pool.ts`, `packages/contracts/openapi/kernel.openapi.json`.
- Issues [#107](https://github.com/tachkovsa/plerni/issues/107), [#108](https://github.com/tachkovsa/plerni/issues/108), [#109](https://github.com/tachkovsa/plerni/issues/109), [#110](https://github.com/tachkovsa/plerni/issues/110).
- [ADR-0002](0002-orm-data-layer.md), [ADR-0004](0004-plugin-isolation-topology.md), [ADR-0006](0006-ipc-flow-control.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0014](0014-error-envelope.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md).
