---
name: plerni-falsification-review
description: Adversarial "guilty until proven done" review protocol for Plerni PRs — attacks every AC-*, verifies CI artifacts over prose claims, audits frozen test diffs and TEST-AMENDMENT entries, enforces hardwired bug ownership (Principle 20), and produces a revision-bound review receipt.
---

# Plerni Falsification-First Review Protocol

Governed by [`AGENTS.md`](../../../AGENTS.md) §4, [`docs/ai/model-routing.md`](../../../docs/ai/model-routing.md), and [ADR-0022](../../../docs/adr/0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md).

## 1. Starting Hypothesis

Assume **the PR is broken, incomplete, or vacuous** until observed evidence proves otherwise. Agreement is not evidence; verification is evidence (Principle 18).

## 2. Verification Checklist (Mandatory)

1. **Pin exact `HEAD SHA`** — any new commit invalidates the receipt.
2. **Scope & `NOT-list` (`AGENTS.md §4.1`):** verify every modified path matches `allowed_paths` and zero `NOT-list` items or domain nouns leaked into `apps/kernel/src/`.
3. **CI Artifacts Over Prose:** inspect actual CI run results / TAP logs / `kysely-codegen` diff / Playwright artifacts for the exact `HEAD SHA`. Reject unbacked "gates pass" claims.
4. **Test Integrity & `TEST-AMENDMENT` Audit:**
   - Diff every `*.test.ts` change between `RED` (or base) and `HEAD`.
   - Flag any weakened assertion, added `.skip`/`.todo`, mock replacing a real DB/RLS invariant, or `setTimeout` sync sleep as a **BLOCKER**.
   - Any modified `[AC-*]` expectation requires an explicit `TEST-AMENDMENT: <AC-ID> | reason | old -> new` entry justified against the spec.
5. **Active Falsification Battery (attempt to break the PR):**
   - Cross-tenant isolation (`tenant A` vs `tenant B`, missing context, `FORCE RLS`, vacuity proof).
   - Authorization boundaries (`service_principal` or MCP on `sensitive`/`destructive` → `403 FORBIDDEN`, expired delegation, same-tenant peer denied).
   - Concurrency & idempotency (`409 CONCURRENCY_CONFLICT`, duplicate `Idempotency-Key`, stale fencing token).
   - Data/PII classification (`pii:a|b|c` annotations present, zero secrets or raw PII in logs/envelopes).
   - Contract & duplication rules (`R1.1` OpenAPI matches registry, `R1.5` no duplicate list routes, no copied scope SQL).
6. **Hardwired Bug Ownership (Principle 20):**
   - Every defect discovered during review—even pre-existing or out-of-scope—must either be fixed in-PR (if trivial & in-scope) or immediately filed as a sanitized GitHub Issue (`kind/bug`, exact `HEAD SHA`, repro, zero private markers) and linked in `Spotted Bugs & Ownership`.

## 3. Output Format

1. **Verdict:** `ACCEPT` | `ACCEPT-WITH-CHANGES` (zero open BLOCKERs) | `REJECT` (any open BLOCKER).
2. **Falsification Table:** `AC-ID | Test / CI Artifact | Attempted Falsification | Observed Result`.
3. **Findings by severity:** `[BLOCKER|MAJOR|MINOR|NIT] file:line — issue (exploit/impact + fix) [disposition]`.
4. **Spotted Bugs & Ownership:** filed `#issue` links or explicit `None observed`.
5. **Verified vs Not Verified** + **Review Receipt** per `AGENTS.md §4.5` and `docs/ai/model-routing.md`.
