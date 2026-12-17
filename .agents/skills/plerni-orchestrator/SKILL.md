---
name: plerni-orchestrator
description: Multi-agent wave orchestration for Plerni — track routing (Fast vs Full), context economics (dispatcher-only main thread, path-not-content reports, one Review Packet per PR, fresh-agent rounds), adaptive RAM caps, post-wave consolidated typecheck, cross-PR conflict checks, and bug dispatch.
---

# Plerni Orchestrator Protocol

Governed by [ADR-0022](../../../docs/adr/0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md) and [`AGENTS.md`](../../../AGENTS.md).

## 1. Track Selection

- **Fast Track** (bugfixes, refactors inside existing contracts, non-UI kernel tasks):
  `Spec Card / Issue → Contract + Red Tests → Implementer → Gates → Falsification Review (+ docs/ai/model-routing.md receipt for risk: high) → Squash-Merge`.
- **Full Product Feature Track** (new user-facing feature, shell route, declarative plugin screen/widget, A2UI Macro-Template, BDUI block):
  `Discovery & Spec Card → Viability Stress-Test → UX/FSD Design → Editorial Check → Gallery + SDD/TDD Implementation → Visual QA + Falsification Review (+ docs/ai/model-routing.md receipt for risk: high) → Demo Seed & User Docs → Squash-Merge`.

## 2. Context Economics (Mandatory)

1. **Orchestrator dispatches; it does not dump raw logs.** Redirect long outputs (`typecheck`, integration suites, full diffs) into `temp/<stream>/logs/` and inspect only exit codes and tail summaries.
2. **Sub-agents return a path, not an essay.** Every sub-agent writes detailed findings to `temp/<stream>/reports/<slice>.md` and returns at most 3 lines: `STATUS: DONE|BLOCKED|PARTIAL`, one-line outcome, and report path.
3. **One Review Packet per PR, built once before any reviewer runs.** Include: full `git diff`, **untruncated call sites** of every changed symbol, applicable invariants/ADRs, and existing similar implementations (to surface duplication). Never truncate call-site lists.
4. **Fresh agent per review round.** Do not resume a builder across rounds 3+ (replaying old transcripts wastes 3×–4× context). Spawn a fresh implementer handed the branch, Review Packet, and structured findings.
5. **One wave per session.** After merging a wave and updating task statuses, compact or start a fresh session rather than carrying stale history.

## 3. Adaptive RAM Caps & Post-Wave Barrier

- Check available memory before launching a parallel wave.
- Cap concurrent resource-heavy agents (Docker, PostgreSQL, Playwright, builds) at `clamp(floor(available_GiB / 4), 1, 4)`.
- **Consolidated typecheck/build barrier:** do not run parallel `tsc`/`build` inside multiple worktrees simultaneously; merge the wave and run one consolidated `typecheck` with `--max-old-space-size`.

## 4. Merge Discipline & Cross-PR Hygiene

- **Cross-PR conflict check:** when multiple open PRs touch overlapping files or contracts, diff them against each other and publish an explicit merge order.
- **Never lower the merge bar to go faster — split and dispatch.** If a PR accumulates out-of-scope defects by round 3, file tracked GitHub issues (`kind/bug`), dispatch dedicated builders for them, and let the PR close cleanly on its own `AC-*` scope.
- **Re-verify earlier fixes:** when round N+1 modifies code touched in round 1, explicitly re-verify round 1's invariant test.
