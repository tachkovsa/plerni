# ADRs

Architectural Decision Records. Short, dated, and they explain **why**, not just what.

- Get the next free number by listing this directory — never trust a number written in prose.
- New SDK capability or trust boundary → ADR first (spec §13).
- Acceptance follows [`../ai/model-routing.md`](../ai/model-routing.md). When every drafting model family is known, the reviewer is a human or an agent from a different model family than every generator, and the receipt states that separation. When a drafting family is unknown, the maintainer decision of 2026-10-26 accepts the record on a review by the project's maintainer-designated assistant reviewer plus a clean Codex review of the exact head. A human review is not required on that path. The receipt names that exact head, states that the review was done under this maintainer rule, and carries no human-review claim and no family-separation claim.

The pre-implementation decision record (32 decisions with evidence and flip conditions) lives in [`../decision-register.html`](../decision-register.html) and is summarized by ADR-0001.

## Index

- [0001 — Kernel + equal-citizen plugins](0001-kernel-and-equal-citizen-plugins.md)
- [0002 — ORM / data layer](0002-orm-data-layer.md)
- [0003 — Unified outbox + pg-boss](0003-outbox-pgboss.md)
- [0004 — Plugin isolation topology](0004-plugin-isolation-topology.md)
- [0005 — UI kit + token compiler](0005-ui-kit-token-compiler.md)
- [0006 — IPC flow control](0006-ipc-flow-control.md)
- [0007 — Pooled contamination recovery](0007-pooled-contamination-recovery.md)
- [0008 — Per-plugin capability grants and schema role](0008-capability-grants-and-schema-role.md) (Proposed)
- [0009 — P1 accepts the log on two replicas, with Valkey outside durability](0009-leaderless-replica-log.md) (Proposed)
- [0010 — The platform operator is a tenant, and runtime roles have no bypass](0010-operator-tenant-no-bypassrls.md) (Proposed)
- [0011 — Plugins sign digests; the secret store keeps the keys](0011-digest-signing-port.md) (Proposed)
- [0012 — Adding a plugin leaves the kernel tree unchanged](0012-plugin-addition-leaves-kernel-unchanged.md) (Proposed)
- [0013 — P1 keeps sensitive and destructive actions on human sessions](0013-p1-human-commit-boundary.md) (Proposed)
- [0014 — Frozen error envelope and HTTP status map](0014-error-envelope.md) (Proposed)
- [0015 — Object keys use a derived tenant and plugin prefix](0015-object-storage-prefix.md) (Proposed)
- [0016 — Unified declarative UI catalog, Plerni A2UI 1.0 profile, and bounded BDUI](0016-unified-declarative-ui-a2ui-bdui.md) (Proposed)
- [0017 — Persistent copilot rail, typed screen handles, WebMCP interop, and CUA security](0017-persistent-copilot-rail-and-screen-handles.md) (Proposed)
- [0018 — Bidirectional webhooks and synchronous hook boundary](0018-bidirectional-webhooks-and-sync-hook-boundary.md) (Proposed)
- [0019 — P1 foundation alignment: Hono transport, unified auth, Kysely drift enforcement, kernel CI, and P2 supervisor posture](0019-p1-foundation-transport-kysely-and-ci-alignment.md) (Proposed)
- [0020 — Enterprise scale (10K–1M employees), PostgreSQL 16+ compatibility, read replicas, and InfoSec seams](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md) (Proposed)
- [0021 — TypeScript 7 adoption, 4-tier memory-bounded testing, E2E-ready frontend contract, and API/scope anti-duplication gates](0021-ts7-fast-testing-e2e-and-antiduplication-gates.md) (Proposed)
- [0022 — Autonomous SDD + TDD delivery loop, context economics, falsification-first review, and bug ownership](0022-autonomous-sdd-tdd-falsification-and-bug-ownership.md) (Proposed)
- [0023 — Product & UX anti-slop pipeline (FSD + open skills), living demo data, automated screenshot user docs, living architecture, and enterprise ops pack](0023-product-ux-pipeline-demo-docs-and-ops.md) (Proposed)
- [0024 — Platform-wide PII classification, two-level AI model residency & egress policy, and built-in deterministic guardrails](0024-pii-classification-model-residency-and-guardrails.md) (Proposed)
