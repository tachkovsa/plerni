---
name: plerni-copy-and-glossary
description: Editorial and UX copywriting check for Plerni UI and non-UI text (API error messages, next_step hints, emails, notifications, empty states, confirmation dialogs) — enforces RU/EN parity, canonical glossary, plain language, and honest-UI rules.
---

# Plerni Copy & Glossary Check

Governed by [ADR-0023](../../../docs/adr/0023-product-ux-pipeline-demo-docs-and-ops.md), [`docs/specs/2026-10-12-plerni-design.md`](../../../docs/specs/2026-10-12-plerni-design.md) Principles 2, 4, 7, 12.

## Checklist (applies to BOTH UI and backend-only waves)

1. **The 12-year-old test on every user-visible string:**
   - Applies to API `message` + `next_step`, email subjects/bodies, notification texts, empty states, confirmation dialogs, and labels.
   - Reject raw developer jargon, stack traces, internal SQL/table names, and bureaucratic Russian («осуществление прохождения» → «пройти курс»).
2. **Error completeness (`R3.1` / Principle 4):**
   - Every error states: (a) what happened, (b) what it means, and (c) an actionable `next_step`.
3. **Consequences before confirmation (Principle 7):**
   - `sensitive` and `destructive` dialogs state exact scope, count, and reversibility before the confirm button. Confirm/cancel order never flips (Principle 9).
4. **Honesty over polish (Principle 2):**
   - Reject `"coming soon"`, `"скоро"`, `"в разработке"`, or disabled mystery buttons without an actionable reason.
5. **RU == EN parity & canonical vocabulary (Principle 12):**
   - One canonical term per concept across locales (`docs/glossary/canonical-terms.json` once populated at `K21`); verify long Russian strings fit without clipping or truncation in fixed-width buttons and table headers.
6. **Kernel purity (`AGENTS.md §4.3`):**
   - Learning-domain words belong in plugin locale files, never in kernel source code (`docs/gates/domain-nouns.txt`).
