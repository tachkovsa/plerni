# ADR-0021 — TypeScript 7 adoption, 4-tier memory-bounded testing, E2E-ready frontend contract, and API/scope anti-duplication gates

- **Status:** Proposed · **Date:** 2026-12-17
- **Issues:** [#108](https://github.com/tachkovsa/plerni/issues/108), [#110](https://github.com/tachkovsa/plerni/issues/110)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariants 5–7, 9; §4.3 (bounded query grammar); §9 (UI kit & gallery); §12 (CI gates); §14 (dependency freshness)
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R1.1, R1.5
- **Depends on:** [ADR-0002](0002-orm-data-layer.md), [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md)
- **Number:** Next integer after 0020.

## Context

As Plerni moves into autonomous agent-driven implementation of the remaining P1 kernel tasks and P2–P3 platform layers, four operational failure modes observed in large TypeScript monorepos must be prevented structurally before code volume grows:

1. **Compiler speed and memory consumption:** legacy JS-based TypeScript checking consumes gigabytes of RAM and minutes of CI time as monorepos grow. **TypeScript 7.0** (released July 2026, native Go compiler) delivers 8–12× faster builds and substantially lower memory footprints, works cleanly with Vite 8 and Kysely at the type level, and only lacks a stable JS programmatic API in 7.0.x (affecting legacy `typescript-eslint`, not native Rust linters).
2. **Slow, RAM-hungry test suites:** running unit, contract, database-migration, and browser tests in one monolithic serial runner (`--test-concurrency=1`), re-running migrations from scratch in every test, and leaving pools unclosed causes multi-minute CI queues and OOM failures.
3. **Flaky, retrofitted frontend E2E tests:** bolting Playwright selectors onto an existing UI after it is built leads to brittle CSS selectors, animation timing flakes, and slow UI-click setup steps.
4. **Endpoint proliferation and duplicated scope/query logic:** without mechanical gates, contributors and autonomous agents tend to add single-purpose collection routes (e.g., `GET /users/subordinates`, `GET /users/active`, `GET /users/by-department`) and copy-paste SQL scope predicates (`reports_to` subtrees) across handlers, making every rule change a multi-file hunt.

Separately, a 2026 review of universal React + React Native kits (Tamagui, gluestack-ui) confirmed that none ship MIT enterprise data grids, dense forms, or `ru_RU`/`kk_KZ`/`uz_UZ` locales out of the box—affirming **Ant Design v6** ([ADR-0005](0005-ui-kit-token-compiler.md)) as the web UI kit while keeping `@plerni/ui-schema` and `@plerni/theme-compiler` platform-agnostic for any future native mobile adapter.

## Decision

### 1. Adopt TypeScript 7.0 (`7.0.2+`) and fast native linting

- Upgrade the workspace to **TypeScript 7.0** (`typescript@7.0.2+`, tracked in #110) in a dedicated migration PR that removes any deprecated TypeScript 6 compiler flags and re-runs the [ADR-0002](0002-orm-data-layer.md) `A5` typecheck-RSS benchmark to record the new baseline.
- Use a fast native linter (**Oxlint** or **Biome**, OSI-licensed, verified against `license-audit.mjs` at adoption) for fast, low-memory lint rules instead of introducing a TypeScript-6 side-by-side bridge for `typescript-eslint`. Re-evaluate type-aware `typescript-eslint` rules only after TypeScript 7.1+ ships a stable programmatic API, if a specific rule cannot be enforced natively.
- **Web UI kit affirmed:** keep **Ant Design v6** (`@plerni/ui-catalog` web adapter) per [ADR-0005](0005-ui-kit-token-compiler.md). Because `@plerni/ui-schema` and `@plerni/theme-compiler` ([ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md)) carry zero web/Ant Design imports, a future React Native / Expo client can attach a separate mobile adapter without modifying web screens, plugins, or APIs.

### 2. Four-tier test architecture with explicit time and memory budgets

Every package separates tests strictly into four tiers — never mixing DB/Docker integration into unit runs:

| Tier | Script | Scope & external deps | Budget (target ceiling) |
|---|---|---|---|
| **Tier 1 — Unit** | `test:unit` | Pure functions, schema/token compilers, domain rules; zero DB/Docker/network | ≤ 5 s, ≤ 256 MiB RSS |
| **Tier 2 — Contract** | `test:contract` | OpenAPI generation, breaking-change checks, MCP alignment, UI schema validation, `contract-uniqueness` | ≤ 5 s, ≤ 256 MiB RSS |
| **Tier 3 — Integration** | `test:integration` | Real PostgreSQL (16 + 18 matrix), PgBouncer, Valkey, S3 (`moto`) | ≤ 90 s per shard, ≤ 1024 MiB RSS per worker |
| **Tier 4 — E2E** | `test:e2e` | Playwright browser role-chain walkthroughs & fixture gallery | Sharded (`--shard=1/N`), ≤ 3 min per shard |

**Mandatory integration & CI optimizations:**
- **PostgreSQL Template DB cloning:** run SQL migrations **once** into a template database (`plerni_migrated_tpl`) at test-suite setup; isolated integration suites clone per-worker databases via `CREATE DATABASE ... TEMPLATE plerni_migrated_tpl` (~30 ms) and execute in parallel rather than serially under `--test-concurrency=1` (reserving serial execution strictly for tests that mutate global container state such as PgBouncer restarts or `pg_terminate_backend` pool recovery).
- **Memory caps & leak detection:** pin `--max-old-space-size=1024` per integration worker and require every suite's `after()` hook to close DB/Valkey/HTTP pools cleanly (unclosed handles fail the suite).
- **Affected-only PR execution + full merge/nightly runs:** Turborepo runs affected packages (`--filter=...[origin/dev]`) on PRs (always running core gates and contracts), while merges to `dev` and nightly runs execute the full matrix; enable CI matrix sharding automatically once Tier 3 exceeds 2 minutes.

### 3. E2E-ready frontend contract (from `K21` and P2 day one)

Even though full product UI lands in P2–P3, `K21` and `@plerni/ui-catalog` / `@plerni/ui-renderer` bake E2E ergonomics directly into every rendered component (unified with the Video-CUA rules in [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md) and [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md)):

- **Contract-derived test attributes:** components emit deterministic `data-plerni-route="<routeId>"`, `data-plerni-op="<operationId>"`, `data-plerni-field="<fieldName>"`, `data-plerni-state="idle|loading|error|success"`, and `aria-busy` automatically from the contract and screen descriptor — zero hand-crafted brittle CSS/XPath selectors.
- **Zero animation flakes:** E2E runs with `instantUi` enabled (`motion: false`, `wave={{ disabled: true }}`), prohibiting `waitForTimeout` sleeps in Playwright suites (AGENTS.md §4.2).
- **API-only test seeding & generated Screen Drivers:** E2E specs prepare state through REST/bootstrap APIs (never multi-screen UI setup clicks), consume typed Screen Drivers derived from `NavigationRegistry` + `RouteContract`, and record Playwright traces with `trace: 'on-first-retry'`.

### 4. Mechanical CI gates against API endpoint and scope-logic duplication

1. **Canonical collection + single-source scope resolver:**
   - Every `RouteContract` in `packages/contracts` declares `resourceType` (e.g., `'kernel.directory.user'`) and `operationKind` (`'list' | 'get' | 'create' | 'update' | 'delete' | 'action'`).
   - Variants such as *"list my subordinates"* or *"list users in department X"* are **not** new endpoints (`/users/subordinates`, `/users/by-department`). They extend the bounded filter/scope grammar (`spec §4.3`) on the single canonical collection route (`GET /kernel/directory/users?scope=subordinates&edgeType=reports_to&groupId=...`).
   - On the backend, transitive scope logic lives in **one authoritative module** (`apps/kernel/src/directory/scope.ts` over `kernel.directory_edge_closure`, [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md)) and is composed everywhere (directory listing, `DbPort` AuthZ predicate injection, courses, competencies, reports). Changing how subordinates or delegations resolve updates one function in one file.
2. **Three blocking CI gates:**
   - **`contract-uniqueness` (in `packages/contracts`, lands with #107/`K19` follow-up):** fails CI if two public routes declare the same `(scope, resourceType, operationKind)` for canonical CRUD verbs (`list`, `get`, `create`, `update`, `delete`). Any justified exception requires an explicit allowlist entry and ADR.
   - **`single-source-scope` (architectural import / SQL-reference lint, lands with `K6`/`K7`):** forbids referencing `kernel.directory_edge` or `kernel.directory_edge_closure` in SQL outside `apps/kernel/src/directory/scope.ts` (and schema migrations/tests), preventing agents from copy-pasting subordinate query logic into other handlers.
   - **`duplication-and-dead-code` (`jscpd` + `knip`, `spec §12`):** blocks copy-pasted handler/query blocks above a governed token threshold and newly introduced dead code.

## Consequences

- Type checking becomes ~8–12× faster and uses significantly less RAM, directly improving both local and autonomous agent iteration loops.
- Test runtimes and memory remain bounded as the repository grows across P1–P4, with clear ownership when any tier regresses.
- Frontend E2E and Video-CUA readiness share one set of deterministic attributes and zero-motion rules from `K21` onward.
- Agents cannot proliferate redundant list endpoints or duplicate subordinate/org-hierarchy SQL across the codebase.

## Flip conditions

- If TypeScript 7.0.x hits a hard blocker with a required pinned dependency (`kysely`, `zod`, `@asteasolutions/zod-to-openapi`) during the #110 migration PR, document the exact blocker and expiring exception in #110 and re-test on TypeScript 7.1.
- If a legitimate domain query genuinely requires a distinct read shape incompatible with the canonical collection's bounded grammar (for example, an aggregated cross-resource report), register it explicitly as `operationKind: 'action'` or a `ReportQuery` contract rather than bypassing `contract-uniqueness`.

## Sources

Retrieved 2026-12-17.

- TypeScript 7.0 release (`typescript@7.0.2`, native Go compiler, CLI/Vite/Kysely compatibility, programmatic API roadmap in 7.1), npm registry & TypeScript release notes (2026).
- Cross-platform React/React Native UI kit comparison (Tamagui, gluestack-ui, Ant Design v6 — enterprise data grid & Figma availability), 2026.
- [ADR-0002](0002-orm-data-layer.md), [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md).
