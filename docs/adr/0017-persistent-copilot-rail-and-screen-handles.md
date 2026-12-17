# ADR-0017 — Persistent copilot rail, typed screen handles, WebMCP interop, and CUA security

- **Status:** Proposed · **Date:** 2026-12-16 (revised 2026-12-17)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariant 2 (API-first parity), §3 (multi-instance SSE via Valkey), §6 (authorization, step-up MFA), §8 (AI gateway, prompt-injection containment, proposals, budgets), §9 (shell layout, no-AI parity), §10 (MCP alignment)
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R1, R4, R6
- **Depends on:** [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0009](0009-leaderless-replica-log.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md)
- **Number:** Next integer after 0016.

## Context

Users interact with modern LXP/LMS platforms through three AI surfaces simultaneously:

1. **Built-in side-panel copilot:** a persistent right-hand panel (~25% width) embedded in the shell layout that survives SPA route transitions, knows the active screen safely without scraping DOM, and can guide or assist UI navigation and form drafting.
2. **External browser agents via WebMCP:** emerging browser-native tool registration (`document.modelContext.registerTool` / `navigator.modelContext`) allowing external browser agents to invoke structured screen tools instead of parsing raw HTML.
3. **High-speed OS-level video computer-use agents (CUAs) and persistent multi-hour autonomous agents:** agents watching live desktop video streams at 100+ clicks/minute and sending real OS mouse/keyboard input (`isTrusted: true`, `navigator.userActivation.isActive === true`) inside a user's logged-in browser session.

OS-level CUAs introduce a critical threat-model shift: because synthetic OS clicks look indistinguishable from physical human clicks to the browser, **neither A2UI `allowedCallers: 'rendererOnly'` nor a plain confirmation modal stops an indirect prompt injection** read from user-generated course text, comments, or an embedded SCORM/LTI iframe. Moreover, a reusable 5-minute step-up window would let a fast OS-level CUA execute dozens of destructive actions after one legitimate human approval, and a 24-hour persistent autonomous agent could exhaust an entire tenant's monthly AI budget or SSE slots.

## Decision

### 1. Persistent AppShell layout and visual tenant pinning (`apps/shell`)

- `AppShell` mounts `TopBar` (contrast **tenant & plane badge** clearly distinguishing `OPERATOR PLANE` from customer tenants to prevent multi-tab confusion by humans and video-CUAs, global `Cmd+K` Command Palette, notification inbox, user menu, WebMCP status badge when active, AI rail toggle), `NavSidebar`, `MainViewport` (`<RouterOutlet />`), and `CopilotRail` (~25% / resizable / collapsible right rail; drawer on narrow viewports).
- `CopilotSessionStore` (conversation turns, active SSE stream, A2UI surfaces, pending `DurableProposal` drafts) lives **above** the SPA router so route changes never unmount the rail or drop streams.
- **URL-addressable state:** filters, tabs, pagination cursors, and active detail drawers reflect in URL query parameters (`useUrlViewState`), and `Cmd+K` exposes every authorized route and command from `NavigationRegistry`.
- **No-AI / offline parity (R6, spec §9):** when AI is disabled by tenant or air-gap policy, `CopilotRail` is omitted and `NavSidebar` + `Cmd+K` cover 100% of workflows (tested in the fixture gallery). Copilot routes are explicitly carved out of the no-AI completion path requirement in `R6`; all domain and admin workflows remain 100% no-AI executable.
- **Third-party content framing:** any future sandboxed external learning content frame (SCORM/cmi5/LTI) renders beneath a non-dismissible host header clearly identifying external learning content, and all system confirmations execute strictly in the top-level window.

### 2. Typed Screen-to-AI Handle (`useScreenHandle`) — DOM scraping is forbidden

- Scraping `document.body`, `innerHTML`, or raw DOM text for assistant context is forbidden.
- Every screen registers a typed handle in `ScreenRegistry` via `useScreenHandle(descriptor)` (explicit in P1 `K21` kernel screens; auto-wired by `@plerni/ui-renderer` for declarative plugin screens in P2).
- **Read contract — `PageContextSnapshot` (`@plerni/contracts`, strict Zod schema):**
  - `schemaVersion: 1`, `tenantId`, `tenantKind` (`'operator' | 'customer'`), `routeEpoch` (monotonic client counter incremented on every route change), `routeId`, optional `operationId`, `pluginId`, `surfaceKind` (`'list' | 'detail' | 'form' | 'workspace' | 'settings'`), `locale`.
  - `entities`: ≤ 20 `{ resourceType, resourceId, displayHint? }` items.
  - `viewState`: active filter values, sort, `selectedIds` (≤ 20 UUIDs, never raw row blobs), `activeTab`.
  - `formDraftMeta`: optional `{ formId, dirtyFields, safeValues? }` including **only** fields explicitly marked `aiReadable: true` (credentials, tokens, and PII default to `false`). The AI gateway additionally enforces the tenant PII egress filter (spec §8) before calling any provider.
  - `availableUiActions`: declared screen-local actions with strict JSON schemas (`additionalProperties: false`) and `requiresUserActivation`.
- **Untrusted-content tainting:** `displayHint`, `viewState` (including URL query filters), `safeValues`, and all MCP read outputs enter the LLM prompt inside an explicit `untrusted_content` data block, never as system instructions.

### 3. Typed client UI actions (`ClientUiAction`) over A2UI 1.0 `callRendererFunction`

Every `callRendererFunction` invocation carries `expectedRouteEpoch`; if `expectedRouteEpoch !== currentRouteEpoch`, the shell rejects it with `CONCURRENCY_CONFLICT` (`reason: 'stale_screen'`; adding `'stale_screen'` to the closed `ERROR_REASONS` set in `@plerni/contracts` lands as an explicit contract PR per [ADR-0014](0014-error-envelope.md)) rather than acting on a screen the user just navigated away from.

- `shell.navigateTo({ routeId, params?, query?, expectedRouteEpoch })`: resolves strictly against the actor's `NavigationRegistry` (raw/external URLs forbidden). Automatic navigation is allowed only when `!isDirty` and the turn did not ingest untrusted content; otherwise it renders a clickable action chip with `requiresUserActivation: true`.
- `screen.applyFilter` / `screen.highlight`: updates local view state and renders a persistent banner (*"Filter applied by assistant [Reset]"*).
- `screen.prefillForm({ formId, values, expectedRouteEpoch })`: writes **only** to fields explicitly marked `aiWritable: true` in the form schema, **refuses to overwrite `dirtyFields`** without explicit user confirmation, requires `requiresUserActivation: true` if the turn ingested untrusted content, marks fields with an "AI-filled" indicator, and **never auto-submits**.
- `proposal.openModal({ proposalId })`: opens `ProposalCard`, which fetches authoritative arguments from `GET /kernel/proposals/:proposalId` (ADR-0016).
- `shell.openExternalUrl({ url })`: strictly `requiresUserActivation: true` + host allowlist check.

### 4. WebMCP adapter over `ScreenRegistry` (external browser agents)

- `apps/shell` ships a thin WebMCP adapter feature-detecting `document.modelContext?.registerTool` (fallback `navigator.modelContext`), active **only** when:
  1. `window === window.top` (paired with strict CSP `frame-ancestors 'none'` against clickjacking), and
  2. Tenant setting `webmcpEnabled === true` (default `false` for `strict_disable` and air-gap profiles).
- **Atomic route binding:** on every route change, previous tools unregister immediately, in-flight calls abort via `AbortController`, and the new screen's complete tool set registers atomically with `routeEpoch` checks and strict schemas (`z.strictObject`, `additionalProperties: false`).
- **Strict surface cap:** external browser agents cannot be trusted to filter indirect prompt injections from UGC on screen. WebMCP therefore exposes **only** `get_screen_snapshot` (including `tenantId` + `tenantKind`, `aiReadable` fields only), `navigate_to` (blocked when `isDirty`), `apply_filter`, and `prefill_draft` (`aiWritable` fields only, never overwrites `dirtyFields`, never submits). WebMCP **never** registers `sensitive`/`destructive` mutations, `proposal.confirm`, or security/OIDC/webhook/key administration tools.

### 5. Dynamic capability discovery, multi-replica SSE, and `/.well-known` hygiene

- **Authenticated capability discovery (`GET /kernel/capabilities`, `mcp: false`):** introduced in P1 (`K18`/`K20`), returns tenant- and actor-scoped `NavigationInventory`, active MCP tool inventory, and (P2+) `SearchProviders`. Cache/ETag keys include `(tenantId, actorId, authzRevision, activationRevision)` so role or delegation expiry invalidates immediately.
- **Unauthenticated `/.well-known/*` hygiene:** static protocol discovery endpoints (e.g., OAuth protected resource metadata or agent discovery pointers) **must never expose** tenant IDs, slugs, organization names, enabled plugin lists, or per-tenant capabilities.
- **Durable multi-replica SSE with `Last-Event-ID`:** Valkey Pub/Sub alone is fire-and-forget and drops chunks on reconnect. Copilot turns (`POST /kernel/copilot/turns`, reconnectable via `GET /kernel/copilot/turns/:turnId/events` with `Last-Event-ID`) persist turn chunks in a bounded ring buffer — either a **Valkey Stream** (`XADD`/`XRANGE` with `MAXLEN` and 15-minute TTL, extending the [ADR-0009](0009-leaderless-replica-log.md) Valkey command allowlist when P3 lands) or a bounded `kernel.copilot_turn_event` table — using Valkey Pub/Sub strictly as a low-latency wake-up hint across replicas. Reconnect endpoints enforce `(tenantId, actorId)` ownership and terminate open SSE streams immediately on `plerni_identity` revocation notifications.
- **Canonical path convention:** kernel-owned routes use `/kernel/...` (consistent with `packages/contracts/src/registry/routes.ts`); plugin routes compose under `/plugins/<pluginId>/...`.

### 6. Security against OS-level CUAs and 24-hour persistent autonomous agents

1. **One-time action-bound cryptographic step-up (amending reusable 5-minute window for high-risk mutations):**
   - For all `destructive` mutations and critical `sensitive` mutations (service principal management, OIDC/RBAC/webhook configuration, key rotation, tenant erasure), confirmation requires a **strictly single-use** WebAuthn/FIDO2 assertion (`userVerification: 'required'`) whose challenge binds cryptographically to `SHA256(proposalId || tenantId || actorId || operationId || canonicalArgs || resourceVersion || nonce)`.
   - A 5-minute or 15-minute reusable step-up window must **not** authorize subsequent `destructive` or critical `sensitive` actions, because an OS-level video CUA could chain dozens of actions inside that window after one human click.
   - *Honest TOTP boundary:* TOTP codes displayed inside a desktop password manager on the same screen can be read by an OS-level video CUA. Regulated deployments (`strict_cua_defense` policy) require hardware FIDO2/WebAuthn or an out-of-band mobile authenticator.
2. **Honest scope of typed confirmation phrases:** visual danger checkpoints + typed resource-name confirmation prevent accidental click-loops and trigger built-in HITL pauses in well-behaved CUAs, but **do not defend** against targeted indirect prompt injection (a video CUA can read and type the phrase). They are layered *with*, never *instead of*, cryptographic step-up.
3. **Click-loop and burst protection:** every mutating HTTP route supports `Idempotency-Key`; Valkey enforces per-session sliding-window burst limits keyed by `(tenant_id, session_id)` and `(tenant_id, session_id, operation_id)` (provisional defaults: ≤ 30 mutations / 10 s and ≤ 5 `sensitive` / 60 s, returning `429 RATE_LIMITED` with `Retry-After` and a security audit alert; fail-closed `503 cache_unavailable` when Valkey is down, isolated from service-principal limits).
4. **Persistent-agent budget and concurrency caps (AI Gateway, P3):** on top of tenant-wide AI budgets (spec §8), enforce per-user active turn concurrency (≤ 2 concurrent SSE streams) and per-user hourly token/cost caps so a 24-hour autonomous agent cannot starve a tenant's budget or connection pool.

## Consequences

- `K21` establishes the permanent `AppShell`, `NavigationRegistry`, `OPERATOR PLANE` badge, and minimal `useScreenHandle` so P2 declarative screens, WebMCP, and P3 Copilot plug in without layout rewrites.
- External browser agents (WebMCP) and high-speed desktop video CUAs work cleanly out of the box without weakening tenant isolation or allowing prompt-injected destructive commits.

## Flip conditions

- If the browser WebMCP API signature changes before P2/P3 stabilization, isolate the change inside the thin shell adapter without altering `ScreenRegistry`, `PageContextSnapshot`, or plugin manifests.
- If multi-tab collaboration requires full-duplex transport beyond SSE + POST actions, add WebSocket transport behind the same `CopilotSessionStore` and turn-event ring buffer.

## Sources

Retrieved 2026-12-16 and 2026-12-17.

- A2UI Project — Specification v1.0 (`callRendererFunction`, `requiresUserActivation`), <https://a2ui.org/>.
- WebMCP browser tool registration (`document.modelContext.registerTool`, `additionalProperties: false`, shared state & atomic registration), W3C / Chrome WebMCP documentation (2026).
- W3C WebAuthn Level 2/3 (`userVerification: 'required'`, challenge binding), <https://www.w3.org/TR/webauthn-2/>.
- [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0009](0009-leaderless-replica-log.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md).
