# ADR-0023 — Product & UX anti-slop pipeline (FSD + open skills), living demo data, automated screenshot user docs, living architecture, and enterprise ops pack

- **Status:** Proposed · **Date:** 2026-12-17
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariants 2, 7, 10; §9 (FSD, Ant Design v6, token compiler, fixture gallery, anti-slop guardrails); §11 (observability & logs); §12 (honest UI, glossary, doc coupling, role-chain verification); §14 (operations, clean-VM install drills)
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R6 · [`../../AGENTS.md`](../../AGENTS.md) §0
- **Depends on:** [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0012](0012-plugin-addition-leaves-kernel-unchanged.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md), [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md), [ADR-0022](0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md)
- **Number:** Next integer after 0022.

## Context

Autonomous AI agents excel at shipping code quickly but routinely fail in four areas that determine whether an enterprise EdTech platform is genuinely usable and maintainable:

1. **AI-slop UI and broken frontend architecture:** generic gradients, placeholder cards, hover-only controls, raw CSS overrides breaking theme overlays, unidiomatic Russian copy, and tangled cross-slice imports.
2. **Stale or missing demo environments and user manuals:** features ship without realistic multi-role data or up-to-date user guides, forcing adopters and evaluators to reverse-engineer the UI.
3. **Architecture documentation drift:** prose and diagrams fall behind the code unless diagrams are checked in CI and coupled to code paths.
4. **Missing day-two operations (support/сопровождение):** corporate IT and InfoSec teams need correlated logs, metrics, ready Grafana dashboards, SLO alerts, SIEM forwarding configs, and reproducible on-prem/air-gap runbooks from the first deployable milestone.

Two repository-specific constraints also surfaced during design review:
- `@axe-core/playwright` (`axe-core`) is licensed under **MPL-2.0**, which `scripts/gates/license-audit.mjs` currently blocks across all `devDependencies` (not just runtime appliance deps).
- Upstream `vercel-labs/agent-skills` (`web-design-guidelines`) fetches rules from GitHub at runtime by default, which violates air-gap posture and CI determinism unless vendored as a pinned local snapshot.

## Decision

### 1. Six-stage Full Product Feature Track (human-grade UX craft)

Every new user-facing capability (`track: full` per ADR-0022) passes six explicit stages:

1. **Product Discovery & User Story:** actor, problem, visible data outcome (Principle 6), API-first parity check, kernel purity check → `Spec Card` (`AC-*`).
2. **Viability & Critical Stress-Test:** adversarial check from HR, L&D, and unprepared-learner perspectives (Principle 1): `empty`, `loading`, `error + next_step`, `FORBIDDEN`, `dependency_disabled`, `aiEnabled = false` parity (`Cmd+K` + navigation), 10K–1M volume (`AsyncSearchSelect` vs `StaticSelect`, ADR-0016), and async status for bulk operations (ADR-0020).
3. **UX/UI Design + FSD v2.1 Pragmatic Architecture:**
   - Compose screens strictly from `@plerni/ui-catalog` (`antd@6` + `lucide-react` + `--plerni-*`, `instantUi`, no hover-only actions, `data-plerni-*` hooks per ADR-0016/ADR-0021).
   - Organize `apps/shell` using **FSD v2.1 pragmatic variant** (`app → pages → widgets → features → entities → shared` with explicit `@x` cross-imports where domain reads require them), enforced mechanically by **`steiger` + `@feature-sliced/steiger-plugin`** (MIT) in CI (activating at `K21`).
4. **Editorial & Copywriting Check (applies to localized UI and user-facing non-UI text):** verify RU == EN key parity, canonical glossary terms (`docs/glossary/canonical-terms.json`, Principle 12), plain human wording (the "12-year-old test" on localized UI copy, shell-mapped error states, emails, empty states, confirmation dialogs, and notifications), mandatory `next_step` in errors, and zero "coming soon" placeholders (Principle 2). Technical kernel wire errors (`ADR-0014`) remain English-only in `apps/kernel/src/transport/` and are mapped by `apps/shell` via `(code, reason)` into localized user copy plus collapsible technical diagnostics.
5. **Fixture Gallery First + Implementation + Role-Chain E2E:** add gallery states (`light`, `dark`, long Russian labels, `aiEnabled = false`, `open-overlay`) before building the screen, then implement and add the multi-role Playwright walkthrough (`e2e/walkthroughs/`).
6. **Visual UI Verification:** capture deterministic Playwright screenshots (`1280×720`, `instantUi`), run `axe-core` WCAG 2.2 AA audit, run the vendored `web-design-guidelines` static checklist, and perform multimodal visual inspection of rendered PNGs for clipping, overlap, contrast in overlays, confirm/cancel order, and AI-slop clichés.

### 2. Portable tool-agnostic agent skills (`.agents/skills/`)

Store reusable agent skills in **`.agents/skills/<name>/SKILL.md`** using the open portable `SKILL.md` standard (strictly role-based and tool-agnostic per AGENTS.md §0, scanned by `private-markers.mjs`):

- **External open-source skills (vendored / pinned snapshots — no runtime network fetches):**
  - `feature-sliced-design` (based on `feature-sliced/skills`, MIT, plus a local Plerni overlay enforcing `@plerni/ui-catalog` boundaries),
  - `web-design-guidelines` (pinned MIT snapshot of `vercel-labs/agent-skills` ruleset),
  - `anti-slop-craft` (Apache-2.0, tailored to `--plerni-*` tokens and Ant Design v6).
- **Plerni native skills (Apache-2.0):** `plerni-orchestrator`, `plerni-product-discovery`, `plerni-falsification-review`, `plerni-copy-and-glossary`, `plerni-visual-qa`, `plerni-demo-and-docs`.

### 3. Mechanical UI & accessibility gates (and `MPL-2.0` dev-only license rule)

- **CI gates activating at `K21` (with `apps/shell`):**
  - `steiger` (FSD layer/slice/public-API enforcement),
  - `token-lint` + `dependency-cruiser` (no raw hex/px/style objects, no `antd`/`lucide-react` outside `@plerni/ui-catalog`, no hover-only action hiding),
  - `i18n-glossary-lint` (zero hardcoded JSX strings, RU == EN parity, canonical glossary enforcement, **`no-formal-address` ratchet** enforcing consistent respectful «ты»/«сен» across localized UI, notifications, emails, and AI replies except legal texts — leaving EN-only technical kernel wire errors per ADR-0014 intact — and **cross-locale leak check** catching untranslated Russian inside `en`/`kk`/`uz` bundles),
  - `honest-ui-lint` (dead-CTA check against `NavigationRegistry`/`RouteContract`, banned placeholder strings),
  - Playwright + `@axe-core/playwright` WCAG 2.2 AA checks across gallery states.
- **License-audit amendment for dev-only test tools (`K21`):** extend `scripts/gates/license-audit.mjs` with an explicit, narrow `DEV_ONLY_ALLOWED` set admitting **`MPL-2.0` strictly for non-runtime test/e2e devDependencies** (`@axe-core/playwright` / `axe-core`), while keeping `MPL-2.0` strictly **forbidden** in runtime `dependencies` and appliance container images (verified by negative fixture in `gate-health.test.mjs`).

### 4. Living synthetic demo data & automated screenshot user docs

- **Synthetic Demo Seed Pack (`tools/demo-seed/` + `plugins/<id>/demo-seed/`):**
  - 100% synthetic data (`example.invalid`, zero real names/domains/PII per AGENTS.md §0, scanned by `private-markers.mjs`).
  - Seeds through **public REST APIs only** (never bypassing RLS), with 5 personas (`Admin`, `Author`, `Manager` with `reports_to` team, `Employee`, `Mentor`) and realistic RU + EN edge cases (long Russian titles, overdue/in-progress/completed items, `dependency_disabled` state).
  - Domain plugin seeds live inside `plugins/<id>/demo-seed/` so adding or changing a plugin never touches `apps/kernel` (ADR-0012).
  - **CI gate `demo-seed-smoke`:** runs `seed --profile=demo` **twice consecutively** against a clean DB (proving idempotency) and runs core `R6.1` workflows over the seeded state.
- **Automated Markdown User Docs with Screenshots (`docs/user-guide/{ru,en}/`):**
  - Extend the `R6.1` workflow inventory (`packages/contracts`) with `userGuide: { slug, roles, screenshots[] }` so every user-facing feature requires RU + EN Markdown guides and valid screenshots as part of acceptance.
  - Use a hybrid capture model: editorial Markdown text in `docs/user-guide/{ru,en}/<slug>.md` paired with a Playwright capture runner (`e2e/docs-capture/`) running against `demo-seed` (`1280×720`, `instantUi`, fixed clock, optional `screen.highlight`) to regenerate deterministic images.
  - **Asset storage budget (no Git LFS friction in air-gap):** commit only compressed canonical light-theme WebP/PNG assets (≤ 120 KiB/file) in `docs/user-guide/assets/` up to a **25 MiB** total budget (at which point published screenshots migrate to an orphan `docs-assets` branch or release bundle). Full matrices (`light × dark × overlay × mobile`) publish as PR artifacts for Visual QA.
  - **CI gate `user-docs-freshness`:** verifies RU + EN guide presence for every `R6.1` entry, zero broken/orphan image links, and screenshot freshness on UI changes.

### 5. Living architecture documentation (Mermaid) & Enterprise Ops pack

- **Living Architecture (`docs/architecture/01..07`):** concise flow maps covering system context, tenancy/RLS, auth/revocation, outbox/relay/jobs, plugin admission/IPC, AI/A2UI/proposals, and webhooks/egress, with Mermaid diagrams (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`).
  - **CI gate `mermaid-lint`:** validates Mermaid syntax and rendering using the `mermaid` (MIT) library inside the existing Playwright Chromium instance (avoiding `@mermaid-js/mermaid-cli`'s duplicate Puppeteer/Chromium install; 100% air-gap compatible).
  - **CI gate `doc-coupling` (`spec §12`):** maps code paths (`apps/kernel/src/**`, `packages/contracts/**`) to `docs/architecture/` and `docs/ops/`; requires doc updates or an explicit reviewed `Docs-impact: none` note in the PR.
- **Enterprise Ops & Support Pack (`onprem/` + `docs/ops/`):**
  - Correlated structured JSON logs (`ts`, `level`, `service`, `tenantId`, `actorKind`, `traceId`, `spanId`, `operationId`, `pluginId`, `errorCode`) with default secret/PII redaction.
  - Pre-wired observability overlay (`onprem/docker-compose.observability.yml` + `onprem/observability/`): OTel Collector, Prometheus scrape config, Alertmanager SLO alerts (`OutboxLagHigh`, `PgBossJobStalled`, `PluginRunnerCrashLoop`, `DbPoolWaitSpike`, `QuotaApproaching256MiB`, `AiBudgetReconciliationErrors`, `BackupVerifyFailed`), and ready Grafana dashboards.
  - SIEM/log forwarding templates (`onprem/siem/`): Vector / Fluent Bit examples for Loki, Syslog RFC 5424, and Audit Stream Port forwarding (ADR-0020).
  - Operator runbooks (`docs/ops/`): `install-compose.md`, `install-airgap.md`, `backup-and-restore.md`, `upgrade-and-rollback.md`, `incident-triage.md` — verified periodically by a clean-VM install drill (spec §14).

### 6. Phased activation (zero dead dependencies)

- **Now (before `#107–#110`):** land ADR-0022/0023/0024, PR/issue template updates, core `.agents/skills/` playbooks, and `docs/architecture/01..04` reflecting already-shipped P1 kernel code. Do **not** add `steiger`, `playwright`, `@axe-core/playwright`, or `mermaid` to `package.json` until `apps/shell` exists.
- **P1 (`K21`, `K24`, `K26`):** activate `onprem/observability/` and `docs/ops/` with `K24`/`K26`; activate `steiger`, Playwright, `MPL-2.0` dev-only `axe-core`, UI lints, `mermaid-lint`, initial `tools/demo-seed/`, and initial admin `docs/user-guide/` at `K21`.
- **P2–P4:** add plugin `demo-seed` contract and `doc-coupling` in P2; full 6-stage Track B + `user-docs-freshness` in P3; `onprem/helm/`, `onprem/siem/`, and automated clean-VM install drills in P4.

## Consequences

- Frontend quality, FSD boundaries, RU/EN copy, demo datasets, user screenshots, architecture diagrams, and enterprise ops artifacts become first-class, mechanically audited deliverables.
- Air-gap deployments remain clean (vendored skill snapshots, zero Git LFS dependency, zero Puppeteer duplication, zero `MPL-2.0` in runtime images).

## Flip conditions

- If `docs/user-guide/assets/` exceeds 25 MiB (or 250 files), move binary screenshots to a dedicated `docs-assets` orphan branch or release-build artifact pipeline while keeping Markdown and manifests in `dev`.
- If a pure-MIT/Apache-2.0 WCAG 2.2 AA audit engine reaches parity with `axe-core`, drop the `DEV_ONLY_ALLOWED` `MPL-2.0` exception in `license-audit.mjs`.

## Sources

Retrieved 2026-12-17.

- Feature-Sliced Design official agent skill (`feature-sliced/skills`, MIT) and `steiger` / `@feature-sliced/steiger-plugin` linter (MIT), <https://feature-sliced.design/>.
- Vercel Labs `web-design-guidelines` skill (`vercel-labs/agent-skills`, MIT), <https://github.com/vercel-labs/agent-skills>.
- Open `SKILL.md` portable agent-skill format & Playwright screenshot documentation patterns.
- `scripts/gates/license-audit.mjs` (verified `ALLOWED` license set excludes `MPL-2.0`).
- [ADR-0005](0005-ui-kit-token-compiler.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md), [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md), [ADR-0022](0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md).
