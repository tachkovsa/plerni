# ADR-0016 — Unified declarative UI catalog, Plerni A2UI 1.0 profile, and bounded BDUI

- **Status:** Proposed · **Date:** 2026-12-16 (revised 2026-12-17)
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariants 1, 2, 7, 10; §8 (AI gateway, proposals, action classes); §9 (declarative plugin UI, tokens, accessibility); §12 (honest UI, token lint)
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R1.3, R4, R6
- **Depends on:** [ADR-0005](0005-ui-kit-token-compiler.md) (`antd@6` + `lucide-react` + `--plerni-*` compiler), [ADR-0013](0013-p1-human-commit-boundary.md) (action classification and human commit boundary)
- **Number:** Next integer after 0015.

## Context

Plerni's UI architecture has three declarative UI producers:

1. **Plugin declarative UI (P2):** developer-authored screens, forms, lists, settings, and widgets declared in plugin manifests so no plugin JavaScript runs in the host page before P5 (spec §9, ADR-0005).
2. **AI-generated conversational UI (P3):** interactive widgets streamed by the AI assistant directly inside the copilot rail and proposal surfaces, following the **A2UI 1.0** open protocol (Apache-2.0).
3. **Admin-configured BDUI / SDUI (late P3 / P4):** tenant-configurable portal homepages, role dashboards, program showcases, and custom extension forms stored in the database and rendered by the shell without code deploys.

Building three separate UI schema languages or renderers would multiply maintenance cost, fragment `--plerni-*` token enforcement and WCAG 2.2 AA compliance, and create a migration trap if low-level widget trees were stored in tenant databases for complex interactive screens. At the same time, [ADR-0005](0005-ui-kit-token-compiler.md) Decisions 3 and 8 strictly forbid importing `antd` or React inside the server-side theme compiler or kernel services, so package boundaries must stay clean.

CIS on-prem and air-gap deployments also rely heavily on local or mid-sized LLMs (8B–32B models, GigaChat, YandexGPT), where freeform generation of deep JSON component graphs with cross-referenced IDs and data-model bindings fails at high rates unless structured generation is tiered.

## Decision

1. **Clean package split honoring ADR-0005 Decisions 3 and 8.**
   - **`@plerni/ui-schema`** (zero React, zero Ant Design, zero browser dependencies; shared by kernel/AI gateway, plugins, and shell): closed Zod schemas for the component catalog, declarative screen/form descriptors, A2UI 1.0 surface/function constraints, and Bounded BDUI page specs.
   - **`@plerni/theme-compiler`** (`colorjs.io` only; zero React, zero Ant Design): `compileTheme(defaults, override)` running identically on server publish and browser preview per ADR-0005 Decision 3.
   - **`@plerni/ui-catalog`** (shell-only web re-export allowlist): **Ant Design v6 (`antd@6`)** + `lucide-react` wrappers (affirmed per [ADR-0005](0005-ui-kit-token-compiler.md) and [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md)) enforcing `--plerni-*` semantic tokens only, zero raw hex colors or inline style objects, WCAG 2.2 AA, fixed confirm/cancel order, and redundant non-color status signals. Because `@plerni/ui-schema` and `@plerni/theme-compiler` are platform-agnostic, a future React Native / Expo client can attach a separate native adapter without changing web screens or plugins.
   - **`@plerni/ui-renderer`** (shell-only, P2): single renderer for Plugin Declarative UI, A2UI 1.0 streams, and Bounded BDUI specs over `@plerni/ui-catalog`.

2. **Agent- and video-CUA-safe primitives inside `@plerni/ui-catalog` (mechanically verifiable).**
   - **`instantUi` mode:** `ConfigProvider` supports `theme={{ token: { motion: false } }}` and `wave={{ disabled: true }}` (activated automatically on `prefers-reduced-motion: reduce` or explicit user/agent toggle) so modals, drawers, and popovers settle with zero transition delay; verified in the fixture gallery.
   - **No hover-only actions:** CSS lint and gallery tests forbid hiding table/card actions (`opacity: 0` / `display: none`) until `:hover`. Primary actions or click-opened overflow menus remain visible with hit targets ≥ 24×24 px (WCAG 2.5.8; 32 px target for dense toolbars).
   - **Bounded selects:** split into `StaticSelect` (`virtual={false}` for full screen-reader visibility, runtime/contract cap `options.length <= 100`) and `AsyncSearchSelect` (server-side keyset search, page size ≤ 50) so large directories (100K–1M users) never freeze the browser.
   - **Deterministic flight state and inline status:** `ActionButton` and forms automatically set `aria-busy={pending}`, disable duplicate submits while in flight, attach a stable per-attempt `Idempotency-Key` (reset only on user input change), expose `data-plerni-op="<operationId>"`, and render persistent inline status badges rather than relying on transient toasts alone.

3. **Plerni A2UI 1.0 profile (P3).**
   - The AI assistant streams UI using A2UI 1.0 envelope messages (`createSurface`, `updateComponents`, `updateDataModel`, `deleteSurface`) and bidirectional catalog function RPC (`callRendererFunction` / `rendererFunctionResponse`, `callAgentFunction` / `agentFunctionResponse`) over `@plerni/ui-schema`.
   - Branding and theming remain decoupled from protocol payloads (matching A2UI 1.0's removal of hardcoded theme colors and ADR-0005's `--plerni-*` contract).
   - **Catalog function `allowedCallers` and `requiresUserActivation`:**
     - `allowedCallers` governs catalog functions (not envelope messages):
       - `rendererOnly` (default): `proposal.confirm`, `proposal.reject`, local form edits, and tab switches. The agent cannot invoke confirmation functions.
       - `agentOnly`: renderer-side UI-assist functions invoked via `callRendererFunction` (`shell.navigateTo`, `screen.applyFilter`, `screen.highlight`, `screen.prefillForm`, `proposal.openModal`, `shell.openExternalUrl` — defined in [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md)).
       - `rendererOrAgent`: read-only refinement and draft-refresh functions callable via `callAgentFunction` from interactive widgets.
     - `routine` interactive widget actions carry `requiresUserActivation: true` (or explicit audited delegation). `sensitive` and `destructive` actions in A2UI widgets never execute mutations directly; clicking opens the durable-proposal ceremony with server-recomputed impact preview and one-time cryptographic step-up (ADR-0013, ADR-0017).
   - **Anti-spoofing rule for `ProposalCard` and `RefusalCard`:** `ProposalCard` renders **exclusively** from the authoritative server snapshot (`GET /kernel/proposals/:proposalId`) and `RefusalCard` (`ui.show_refusal`) renders **exclusively** from server-emitted guardrail envelopes; both ignore any agent `updateDataModel` mutations targeting their fields, preventing visual substitution of approval arguments or refusal notices.
   - **Hard surface bounds:** at most 8 live surfaces per copilot session, tree depth ≤ 8, nodes ≤ 100 per surface, and `dataModel` payload ≤ 64 KiB per surface.

4. **Tiered A2UI generation for CIS and local LLMs.**
   - **Tier 1 — Server-side Macro-Templates (default for local / 8B–32B / non-frontier models):** the model invokes flat structured UI intents (`ui.show_table`, `ui.show_entity_summary`, `ui.show_proposal_draft`, `ui.show_refusal`, `ui.show_form`, `ui.show_checklist`, `ui.suggest_navigation`), and a deterministic server-side compiler emits valid, localized, WCAG-compliant A2UI 1.0 streams.
   - **Tier 2 — Freeform A2UI:** enabled only via an explicit provider/model capability flag (`freeform_a2ui`) where reliable constrained decoding is verified.
   - **Validation and fallback:** the AI gateway validates every outbound A2UI frame against `@plerni/ui-schema`, acyclic graph checks, surface bounds, and `allowedCallers` before streaming. On failure, at most one targeted repair pass runs; persistent failure degrades cleanly to plain text plus safe navigation chips.

5. **Bounded BDUI in a plugin — never "Total BDUI" and never in the kernel.**
   - Tenant-configurable BDUI lives in a first-party plugin (`portal_workspaces`, schema `plugin_portal_workspaces`, late P3 / P4) obeying `tenant_id NOT NULL`, `FORCE RLS`, and zero kernel edits (ADR-0012).
   - **Allowed BDUI scope (two bounded surfaces only):**
     1. *Composable portal and role workspace pages:* assembled from plugin-registered high-level widgets (capped at ≤ 16 widgets per page to bound IPC fan-out; each widget declares its own versioned parameter schema) plus safe content blocks (`HeroBanner`, sanitized `RichMarkdown` prohibiting raw HTML and external image URLs to prevent tracking-pixel PII leaks and air-gap CSP breaks, `LinkTileGrid`, `KpiCard`).
     2. *Custom extension fields and forms:* schema definitions live in `portal_workspaces`, while entity-owned values persist in a `custom_fields jsonb` column inside the owning plugin's own table (preserving single-WorkUnit transactional atomicity and avoiding cross-schema joins), validated through `portal_workspaces`'s public schema-check contract.
   - **Explicitly excluded from BDUI:** complex interactive editors (course builders, test/quiz editors, drag-and-drop competency matrices, SCORM/cmi5 players, dense bulk-action grids).
   - **Safe persistence, caching, and degradation:** stored specs carry `schema_version`, optimistic `revision`, and `draft | published` status. Publish runs a server-side `compilePageSpec` (null-prototype copy, closed schema validation, verified `routeId` and `widgetId`, strict URL scheme allowlist rejecting `javascript:` and `data:`). Compiled pages cache in Valkey strictly under the tenant- and locale-scoped key `t:<tenantId>:portal:page:<pageId>:<revision>:<activationRevision>:<locale>`. Every widget renders inside a per-widget `ErrorBoundary`: disabling a plugin hides its widget gracefully for end users and displays `dependency_disabled` in the admin editor.

6. **Phased foundation seam.**
   - **P1 (`K21`):** introduces `@plerni/ui-schema`, `@plerni/theme-compiler`, and `@plerni/ui-catalog` so kernel admin screens use the shared allowlist and token contract from day one.
   - **P2:** `@plerni/ui-renderer` renders declarative plugin screens and auto-wires screen handles.
   - **P3:** Plerni A2UI 1.0 profile + Macro-Templates; late P3 / P4 adds `portal_workspaces` (Bounded BDUI).

## Consequences

- Server code (`apps/kernel`, AI gateway, theme publish) imports only `@plerni/ui-schema` and `@plerni/theme-compiler`, keeping ADR-0005's strict ban on `antd`/React outside the shell intact.
- Plugin authors, AI workflows, and tenant admins share one tokenized, WCAG 2.2 AA, CUA-ready component contract with zero duplicated renderers.
- Valkey BDUI caches and `ProposalCard` surfaces are protected against cross-tenant cache poisoning and visual argument spoofing.

## Flip conditions

- If A2UI 1.0 introduces an incompatible protocol revision before P3 implementation, update the A2UI adapter while keeping `@plerni/ui-schema`, `@plerni/ui-catalog`, and the `ProposalCard` / `allowedCallers` security invariants unchanged.
- If enterprise pilots demonstrate a widget class requiring interactive client code beyond `@plerni/ui-catalog`, evaluate adding one governed primitive by ADR or deferring it to P5 Module Federation—never allow arbitrary HTML/JS in declarative specs or BDUI rows.

## Sources

Retrieved 2026-12-16 and verified 2026-12-17.

- A2UI Project — Specification v1.0 (`createSurface`, `updateComponents`, `updateDataModel`, `deleteSurface`, bidirectional `callRendererFunction` / `callAgentFunction`, `allowedCallers`, `requiresUserActivation`, decoupled theming, Apache-2.0 license), <https://a2ui.org/> and <https://github.com/a2ui-project/a2ui>.
- Ant Design v6 `ConfigProvider` (`theme.token.motion`, `wave.disabled`), <https://ant.design/docs/react/customize-theme/>.
- [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0012](0012-plugin-addition-leaves-kernel-unchanged.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md).
