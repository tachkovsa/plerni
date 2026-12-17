# Plerni Living Architecture

Concise, diagram-first flow maps synced with the implemented codebase ([ADR-0023](../adr/0023-product-ux-pipeline-demo-docs-and-ops.md)). Every flow is expressed in Mermaid and kept current by the `doc-coupling` and `mermaid-lint` gates as phases advance.

## Maps

| # | Document | Status | Code anchors |
|---|---|---|---|
| 01 | [System Context & Trust Boundaries](01-system-context.md) | Live (P1 + P2–P3 targets) | `apps/kernel/`, `packages/contracts/` |
| 02 | [Tenancy, RLS & Pool Hygiene](02-tenancy-and-rls.md) | Live (P1 `K1`, `K2`, `K17`) | `apps/kernel/src/tenancy/`, `src/schema/`, `src/plugin/` |
| 03 | [Authentication, Sessions & Revocation](03-auth-and-revocation.md) | Live (P1 local identity & service principals; Valkey/SSE targets) | `apps/kernel/src/identity/`, `src/transport/` |
| 04 | [Outbox Log, Relays & `pg-boss` Jobs](04-outbox-relay-and-jobs.md) | Live (P1 `K13`, `K14`) | `apps/kernel/src/bus/` |
| 05 | Plugin Admission & IPC | Planned (P2) | [ADR-0004](../adr/0004-plugin-isolation-topology.md), [ADR-0006](../adr/0006-ipc-flow-control.md) |
| 06 | AI Gateway, A2UI 1.0, Screen Handles & Guardrails | Planned (P3) | [ADR-0016](../adr/0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](../adr/0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0024](../adr/0024-pii-classification-model-residency-and-guardrails.md) |
| 07 | Bidirectional Webhooks & Egress Containment | Planned (P2–P3) | [ADR-0018](../adr/0018-bidirectional-webhooks-and-sync-hook-boundary.md) |
