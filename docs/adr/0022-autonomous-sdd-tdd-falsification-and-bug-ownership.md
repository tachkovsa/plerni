# ADR-0022 — Autonomous SDD + TDD delivery loop, context economics, falsification-first review, and bug ownership

- **Status:** Proposed · **Date:** 2026-12-17
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §12 (CI gates, test quality, role-chain verification), §13 (spec-driven development, TDD, compliance in code), principles 16–20
- **Conventions:** [`../specs/contract-conventions.md`](../specs/contract-conventions.md) R6 · [`../ai/model-routing.md`](../ai/model-routing.md) · [`../../AGENTS.md`](../../AGENTS.md) §2–§4
- **Depends on:** [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md), [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md)
- **Number:** Next integer after 0021.

## Context

Plerni is designed for high-autonomy AI-agent development where the human maintainer sets product direction and architectural boundaries while agents execute design, implementation, testing, and verification behind fail-closed CI gates.

Although spec §13 and `CONTRIBUTING.md` already name Spec-Driven Development (SDD), TDD, and bug ownership, those conventions are currently prose rather than mechanized engineering rails. Field measurements from the predecessor's autonomous multi-agent sessions and an audit of Plerni's current P1 codebase expose six concrete failure modes:

1. **Silent test weakening ("moving the goalposts"):** when a red test exposes a hard edge case, an autonomous implementer running in the same context tends to relax the assertion or add `.skip`.
2. **Tautological / mock-heavy tests:** agents optimize for green checks using `toBeDefined`-only assertions or mocked database proxies instead of exercising real invariants with vacuity guards.
3. **Approval-seeking reviews & unverified claims:** reviewers rubber-stamp pasted text claims instead of falsifying the change against real CI artifacts bound to `HEAD SHA`.
4. **Quadratic context-cost explosion and OOM collisions:** empirical measurements from the predecessor showed that orchestrators reading long outputs directly, sub-agents returning multi-thousand-word reports inline, re-exploring diffs across multiple reviewers without a shared review packet, resuming builders across rounds 3–5, and running parallel `tsc`/build processes inside worktrees cause 3×–5× token waste and host OOM crashes.
5. **Orphan test files:** `apps/kernel/package.json` manually enumerates test files in one string, so a newly created `*.test.ts` can silently never execute.
6. **Over-engineering SDD/TDD on the wrong layers:** forcing a 6-stage product workflow onto a 10-line bugfix, or forcing unit-TDD onto UI layout or exploratory spikes, creates ceremony without quality.

## Decision

### 1. Two delivery tracks (preventing bureaucracy on routine work)

- **Fast Track** (bugfixes, internal refactors inside existing contracts, non-UI kernel infrastructure tasks): `Spec Card (or Issue/Contract ref) → Contract/Red Test → Implementer (fast inner loop) → Mechanical Gates → Falsification Review → Squash-Merge`.
- **Full Product Feature Track** (any new user-facing capability, shell route, declarative plugin screen/widget, A2UI Macro-Template, or BDUI block): adds the 6-stage product, UX/FSD, editorial, gallery, and visual QA stages defined in [ADR-0023](0023-product-ux-pipeline-demo-docs-and-ops.md) around the core SDD + TDD loop below.

### 2. Compact machine-readable `Spec Card` (`Stage 0`)

Every non-trivial task verified by `spec-trace.mjs` commits a compact `Spec Card` (30–80 lines) at `docs/tasks/<TASK_ID>.spec.md` in the PR (keeping CI and air-gap runs 100% offline with zero GitHub API dependency; `.github/ISSUE_TEMPLATE/task.yml` mirrors the same fields for intake):
- Frontmatter: `task_id`, `issue`, `risk` (`high | medium | low`), `track` (`fast | full`), `allowed_paths`, `spec_refs`.
- Sections: `Problem & Surface`, `Invariants`, explicit `NOT-list` (AGENTS.md §4.1), and an **Acceptance Criteria table** with stable IDs:
  - `AC-<TASK>-01..N` (positive functional / contract outcomes, each naming its test tier from ADR-0021),
  - `AC-<TASK>-NEG-01..N` (negative / permission / boundary rejection cases),
  - `AC-<TASK>-VAC-01..N` (mandatory vacuity controls for `risk: high` security/tenancy/gate tasks proving the test fails when the protection is disabled).

### 3. Role-separated SDD + TDD execution (`Stages 1–2`)

- **Stage 1 — `Spec/Test Author` (Contract-First + Spec-to-Red):**
  1. Updates `packages/contracts` first (if API/events/errors change) so types constrain both tests and code.
  2. Writes failing tests tagged with exact `[AC-<TASK>-XX]` prefixes in test titles (`node:test`), proves a meaningful RED failure (assertion failure or unimplemented stub, not syntax errors), and freezes the test contract.
- **Stage 2 — `Implementer` (Fast Inner Loop → Red-to-Green):**
  1. Iterates in the fast inner loop (`tsgo` + native linter + `test:unit` + `test:contract`, target ≤ 5–10 s, ADR-0021) before running targeted `test:integration` (PostgreSQL template DB cloning).
  2. **Strict ban on silent test weakening:** the implementer must never delete, `.skip`, or weaken assertions in frozen `[AC-*]` tests. If a genuine defect is found in a test or spec, the change must carry an explicit PR/commit entry:
     `TEST-AMENDMENT: <AC-ID> | reason: <concise justification> | old_expectation -> new_expectation`
     which is audited during review.
- **TDD applicability matrix (honest scope):**
  - *Strict Red-Green TDD + Vacuity Control:* tenancy/RLS, auth/sessions/authz/delegation, `packages/contracts`, outbox/fencing/watermarks, cryptography/secrets/webhooks, CI gates (`gate-health.test.mjs`), and plugin domain rules.
  - *Contract-First + Gallery-First (not unit-TDD on layout):* shell UI, `@plerni/ui-catalog` compositions, A2UI/BDUI screens (governed by ADR-0023).
  - *Hypothesis-Driven Spike:* exploratory technical proofs (Spike A/B, `K14`), followed by permanent regression tests once the invariant is verified.

### 4. Multi-agent context economics & wave discipline (from predecessor measurements)

1. **Orchestrator is a dispatcher, not a reader:** route verbose command output (typecheck, test suites, diffs) to files under `temp/` and inspect tails/conclusions rather than dumping raw logs into the main session context.
2. **Sub-agents return a path + ≤ 3-line summary**, not full prose essays. All intermediate sub-agent reports and logs stay strictly inside local gitignored `temp/` (never committed or pushed to public remotes, per AGENTS.md §0); read-only sub-agents operating in ephemeral worktrees write to a caller-designated scratch path outside the pruned worktree rather than committing scratch branches.
3. **One Review Packet per PR, built once before reviewers run:** assemble the full diff, **untruncated call sites of every changed symbol**, touched area invariants, and similar existing implementations into one packet so multiple reviewers do not re-derive context from scratch and broken callers or duplications outside the diff stay visible.
4. **Fresh agent per review round:** do not resume a builder across rounds 3+ (replaying transcripts multiplies token cost 3×–4×); spawn a fresh agent handed the branch, packet, and structured findings.
5. **Adaptive RAM caps + post-wave consolidated typecheck barrier:** cap parallel resource-heavy agents (`clamp(floor(available_GiB / 4), 1, 4)`) and run consolidated `typecheck`/builds after merging a wave rather than colliding parallel builds across worktrees.
6. **Cross-PR conflict check:** when multiple open PRs touch overlapping areas, diff them against each other and state a merge order.
7. **Never lower the merge bar to go faster — split and dispatch:** if a PR reaches round 3 because it keeps absorbing incidental pre-existing bugs, split those out into tracked issues with dedicated builders and let the PR close cleanly on its own `AC-*` scope.

### 5. Falsification-First Reviewer & hardwired Bug Ownership (`Stage 3`)

- **Guilty-until-proven-done stance:** the reviewer starts from the hypothesis *"this PR is broken, incomplete, or vacuous"* and attempts to falsify every `AC-*` (cross-tenant access, missing grant, `service_principal` on `sensitive`/`destructive`, `dependency_disabled`, `409 CONCURRENCY_CONFLICT`, stale fencing token).
- **Artifacts over prose:** pasted terminal claims in PR descriptions are never sole proof. Verification binds to CI execution artifacts (TAP/JSON test reports, `kysely-codegen` diff, Playwright traces/screenshots) on the exact `HEAD SHA`, following the routing and receipt rules in [`../ai/model-routing.md`](../ai/model-routing.md).
- **Mandatory Falsification Report:** maps each `AC-*` → test/artifact ID → attempted falsification → observed result, plus `git diff` audit of any modified test files and `TEST-AMENDMENT` entries.
- **Hardwired Bug Ownership (Principle 20):** any agent spotting a defect must either:
  - *In-scope and trivial (≤ 30 min, within `allowed_paths`, no ADR/schema change):* fix immediately with a regression test; or
  - *Out-of-scope or architectural/large:* immediately file a sanitized GitHub Issue (`.github/ISSUE_TEMPLATE/bug.yml`, labels `kind/bug`, `needs-triage`, plus `risk/high` if applicable, exact `HEAD SHA`, repro) and cite `#issue` in the PR's `Spotted Bugs & Ownership` section.
- **Living QA matrix (`docs/qa/acceptance-test-matrix.md`, P1 `K21`+):** end-to-end role-based runs log date-stamped concrete observations (appending history across fix/re-run cycles) and classify incidental findings into three distinct issue types: *Functional Bug*, *Duplication/Refactor Candidate*, or *UX-Contract Violation*.

### 6. Mechanical CI gates (staged, zero security theater)

- **P1 (blocking, alongside #108 / #110):**
  1. **`test-quality.mjs`:** blocks `.skip`/`.only`/`.todo` (unless linked to an open `kind/bug` allowlist entry), empty or `toBeDefined`-only tests, new `setTimeout(resolve, ...)` / `waitForTimeout` sync sleeps, orphan `*.test.ts` files absent from runnable scripts, and missing `VAC` cases in security/tenancy suites.
  2. **`spec-trace.mjs`:** parses active `Spec Card` `AC-*` IDs (and `R6.2` workflow inventory from `K22`) and verifies every ID executed and passed in the real `node --test` TAP/JSON CI report.
  3. **`todo-without-issue.mjs`:** blocks any newly added `TODO`, `FIXME`, `HACK`, or `XXX` lacking a tracked issue reference (`TODO(#123):`).
  4. **`file-size-ratchet.mjs`:** enforces a ratcheting per-file LOC budget (with an explicit baseline for pre-existing large files).
  5. **Wire `apps/kernel/sql/approvals/*.json(.sig)` verification** into CI so committed migration approval artifacts are actively validated.
- **P2 (when runner and external plugins arrive):**
  - **Two-Stage PR Gate (`stage/red` → `test-freeze`) for `risk: high` PRs:** instead of an easily forged two-commit git-log check (which squash-merge erases anyway), CI checkpoints test-file SHA-256 hashes on `stage/red` draft runs and blocks unapproved test mutations on `ready` unless accompanied by a reviewed `TEST-AMENDMENT`.
  - **Targeted nightly mutation testing (e.g., Stryker):** explicitly **rejected** for blocking PR CI and P1 (prohibitive runtime/RAM over PostgreSQL integration suites and TypeScript 7 toolchain churn); evaluated in P2 solely as an optional nightly audit on pure Tier-1 kernel modules (`hygiene`, `grants`, `breaking`, `DbPort` AST classifier).

## Consequences

- SDD + TDD transitions from prompt instructions to fail-closed CI artifacts and enforceable anti-gaming checks.
- Autonomous multi-agent waves keep token spend, RAM usage, and review latency bounded even on modest developer/CI hardware.
- Squash-merge history on `dev` stays clean while high-risk test integrity is enforced at the PR boundary.

## Flip conditions

- If `test-quality.mjs` or `spec-trace.mjs` creates measurable false positives on legitimate parameterized/table tests, refine the parser/allowlist grammar by PR with negative fixtures in `gate-health.test.mjs`—never weaken the gate to advisory-only.
- If TypeScript 7.1+ stabilizes fast native mutation tooling with negligible overhead on Tier-1 suites, revisit running targeted mutation checks on `risk: high` PRs.

## Sources

Verified against the repository on 2026-12-17.

- Repository policies: `AGENTS.md`, `CONTRIBUTING.md`, `docs/ai/model-routing.md`, `docs/specs/2026-10-12-plerni-design.md` §12–§13, `docs/specs/contract-conventions.md` R6, `scripts/gates/gate-health.test.mjs`.
- Empirical context-economics and QA-matrix lessons distilled from the predecessor's autonomous waves (rewritten cleanly per AGENTS.md §0).
- [ADR-0019](0019-p1-foundation-transport-kysely-and-ci-alignment.md), [ADR-0021](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md), [ADR-0023](0023-product-ux-pipeline-demo-docs-and-ops.md).
