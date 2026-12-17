# Plerni Agent Skills

Portable, tool-agnostic skills (`SKILL.md`) governing autonomous development, review, UX craft, and verification on Plerni ([ADR-0022](../../docs/adr/0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md), [ADR-0023](../../docs/adr/0023-product-ux-pipeline-demo-docs-and-ops.md)).

All skills follow `AGENTS.md §0` (role-based only; zero private tooling, model identities, or machine-local paths).

## Active in P1 (kernel & process)

- [`plerni-orchestrator`](plerni-orchestrator/SKILL.md) — Multi-agent wave dispatch, context economics, Review Packet assembly, adaptive RAM caps, and post-wave verification barriers.
- [`plerni-product-discovery`](plerni-product-discovery/SKILL.md) — Compact `Spec Card` authoring (`AC-*`, `NEG`, `VAC`, `NOT-list`) and critical viability stress-testing.
- [`plerni-falsification-review`](plerni-falsification-review/SKILL.md) — Falsification-first ("guilty until proven done") review protocol, `TEST-AMENDMENT` audit, and hardwired bug ownership.
- [`plerni-copy-and-glossary`](plerni-copy-and-glossary/SKILL.md) — Editorial check for RU/EN user-facing UI and non-UI copy (API errors + `next_step`, emails, empty states, notifications).

## Activating at `K21` / P2–P3 (with `apps/shell`, `tools/demo-seed`, and `docs/user-guide`)

- `feature-sliced-design` — Vendored MIT skill from `feature-sliced/skills` + Plerni `@plerni/ui-catalog` overlay (enforced in CI by `steiger`).
- `web-design-guidelines` — Pinned MIT snapshot from `vercel-labs/agent-skills` (offline/air-gap safe; no runtime fetches).
- `anti-slop-craft` — Apache-2.0 anti-slop rules bound to `--plerni-*` tokens and Ant Design v6.
- `plerni-visual-qa` — Multimodal inspection across 5 fixture-gallery slices (`light`, `dark`, long `ru`, `aiEnabled=false`, `open-overlay`).
- `plerni-demo-and-docs` — Updating synthetic `demo-seed` fixtures and Playwright user-guide screenshot capture scenarios.
