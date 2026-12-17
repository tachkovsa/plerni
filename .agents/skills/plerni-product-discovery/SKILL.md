---
name: plerni-product-discovery
description: Stage 0 Spec Card authoring and Viability Stress-Test for Plerni tasks — defines AC-* acceptance IDs, NEG/VAC cases, NOT-list, allowed_paths, PII classes, no-AI parity, and 10K-1M scale checks before any test or code is written.
---

# Plerni Product Discovery & Viability Stress-Test

Governed by [ADR-0022](../../../docs/adr/0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md), [ADR-0023](../../../docs/adr/0023-product-ux-pipeline-demo-docs-and-ops.md), and [ADR-0024](../../../docs/adr/0024-pii-classification-model-residency-and-guardrails.md).

## 1. Compact `Spec Card` Format (30–80 lines)

Commit `docs/tasks/<TASK_ID>.spec.md` in the PR (required for offline CI `spec-trace.mjs`; `.github/ISSUE_TEMPLATE/task.yml` mirrors these fields at issue intake):

```markdown
---
task_id: <ID>
issue: <number>
risk: high | medium | low
track: fast | full
allowed_paths:
  - <repo-relative-dir/>
spec_refs: ["spec §...", "ADR-...."]
---
## Problem & Surface
Concise statement of routes, tables, ports, or UI surfaces changed.

## Invariants & PII Classification
- Security, tenancy, idempotency, and kernel-purity invariants.
- Every new DB column declares `pii:a`, `pii:b`, or `pii:c` (ADR-0024).

## NOT-list (AGENTS.md §4.1)
- Explicit out-of-scope items and forbidden edits.

## Acceptance Criteria
| ID | Tier | Outcome / Oracle |
|---|---|---|
| AC-<ID>-01 | unit | ... |
| AC-<ID>-02 | integration | ... |
| AC-<ID>-NEG-01 | contract | Invalid input / unauthorized caller rejected with closed error code + `next_step`. |
| AC-<ID>-VAC-01 | integration | Vacuity control: disabling the guard makes AC-<ID>-02 fail. |
```

## 2. Mandatory Viability Stress-Test (`track: full`)

Before UI or implementation starts, explicitly challenge the story against every row:
1. **Unprepared-user test (Principle 1):** Can an HR specialist, manager, or employee finish the flow without hidden tribal knowledge?
2. **All five UI states:** `empty`, `loading` (`aria-busy`), `error` (what happened + what it means + `next_step`), `FORBIDDEN`, and `dependency_disabled` (when an optional plugin is turned off).
3. **No-AI parity (`R6`):** Does 100% of the flow work cleanly with `aiEnabled = false` via `Cmd+K` and navigation?
4. **Canonical API check (`R1.5` / ADR-0021):** Does this reuse the canonical collection route + bounded filters instead of creating a duplicate list endpoint?
5. **Enterprise 10K–1M scale (ADR-0020):** Does it avoid `StaticSelect` > 100 options, avoid synchronous 100K-row `WorkUnit` expansion, and avoid serializing on a single tenant row?
6. **Role-chain visibility (Principle 6):** How do consequences appear on every affected persona's surface (Author → Employee → Manager → Admin)?
