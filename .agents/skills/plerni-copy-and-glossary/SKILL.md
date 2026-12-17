---
name: plerni-copy-and-glossary
description: Editorial and UX copywriting check for Plerni UI and non-UI text (API error messages, next_step hints, emails, notifications, empty states, confirmation dialogs) — enforces RU/EN parity, canonical glossary, plain language, and honest-UI rules.
---

# Plerni Copy & Glossary Check

Governed by [ADR-0023](../../../docs/adr/0023-product-ux-pipeline-demo-docs-and-ops.md), [`docs/specs/2026-10-12-plerni-design.md`](../../../docs/specs/2026-10-12-plerni-design.md) Principles 2, 4, 7, 12.

## Checklist (applies to BOTH UI and backend-only waves)

1. **The 12-year-old test on every localized user-visible string:**
   - Applies to shell UI copy, shell-rendered error states (mapped from kernel `(code, reason)`), email subjects/bodies, notification texts, empty states, confirmation dialogs, and AI replies. (Technical kernel wire errors in `apps/kernel/src/transport/` stay English-only per ADR-0014 for API/integration callers, while still providing clear `message` + `next_step`.)
   - Reject raw developer jargon, stack traces, internal SQL/table names, and bureaucratic Russian («осуществление прохождения» → «пройти курс»).
2. **Error completeness (`R3.1` / Principle 4):**
   - Every error states: (a) what happened, (b) what it means, and (c) an actionable `next_step`.
   - Admin and operational surfaces use a **two-layer error**: plain-language summary + `next_step` on top, collapsible technical diagnostics (`traceId`, error code, raw cause) underneath.
3. **Consequences, Undo & progressive complexity (Principles 6–7, 9):**
   - Reversible low-risk actions use **Undo** instead of confirmation modal spam.
   - `sensitive` and `destructive` actions live in a visually isolated `Danger Zone` and state exact scope, count, and reversibility before the confirm button. Confirm/cancel order never flips.
   - Long-running async operations allow the user to leave the screen and return via truthful intermediate state + notification/email.
4. **Honesty over polish (Principle 2):**
   - Reject `"coming soon"`, `"скоро"`, `"в разработке"`, or disabled mystery buttons without an actionable reason.
5. **RU == EN parity, respectful informal address & canonical vocabulary (Principle 12):**
   - Product copy (UI, API errors, emails, notifications, AI replies — excluding legal/contractual texts) consistently uses respectful informal address (**«ты»** in Russian, **«сен»** in Kazakh — never mixing «ты» and «вы» in the same surface; checked mechanically by the `no-formal-address` gate + untranslated-locale leak check at `K21`).
   - One canonical term per concept across locales (`docs/glossary/canonical-terms.json` once populated at `K21`); verify long Russian strings fit without clipping or truncation in fixed-width buttons and table headers.
6. **Kernel purity (`AGENTS.md §4.3`):**
   - Learning-domain words belong in plugin locale files, never in kernel source code (`docs/gates/domain-nouns.txt`).
