# 01 — System Context & Trust Boundaries

Source of truth: [`docs/specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §2–§4, [ADR-0001](../adr/0001-kernel-and-equal-citizen-plugins.md), [ADR-0004](../adr/0004-plugin-isolation-topology.md), [ADR-0020](../adr/0020-enterprise-scale-10k-to-1m-and-infosec-seams.md).

```mermaid
flowchart TB
    subgraph Clients["Clients (Browser / API / External Agents)"]
        Shell["Shell SPA (React 19 + Ant Design v6 + CopilotRail)"]
        APIOnly["Headless API / MCP / WebMCP Clients"]
        ExtSys["External Corporate Systems (HRIS / SIEM / Webhooks)"]
    end

    subgraph KernelPlane["Kernel Replicas (Node.js + Hono behind Web-standard handler)"]
        HTTP["Transport + Unified AuthN + Route Registry"]
        Services["Tenancy/RLS · Identity · Directory/AuthZ · Audit · Storage · Secrets · Outbox/pg-boss"]
        AIGW["AI Gateway (P3): PII Egress Policy · Guardrails · Budgets · A2UI 1.0"]
        Egress["Brokered HttpEgressPort (P2, anti-SSRF) + Inbound Webhook Ingress"]
    end

    subgraph RunnerPlane["Plugin Runners (M replicas, internal-only network — NO direct egress)"]
        Sup["Supervisor (mTLS to Kernel, NDJSON/stdio to children)"]
        P1["First-party Plugins (same SDK & admission)"]
        P2["Third-party Plugins"]
    end

    subgraph DataPlane["Stateful Infrastructure"]
        PgB["PgBouncer (transaction mode)"]
        PG["PostgreSQL 16+ Primary (FORCE RLS + per-plugin schemas)"]
        PGRO["PostgreSQL Read Replicas (per-replica shards, ADR-0020)"]
        Valkey["Valkey (cache / rate-limit / pubsub / turn streams)"]
        S3["S3-compatible Storage (t/ + AV quarantine q/)"]
    end

    Shell --> HTTP
    APIOnly --> HTTP
    ExtSys --> Egress
    HTTP --> Services
    HTTP --> AIGW
    Services --> PgB
    PgB --> PG
    Services --> PGRO
    Services --> Valkey
    Services --> S3
    Services <-->|"mTLS mux channels (ADR-0006)"| Sup
    Sup <-->|"Framed NDJSON over stdio"| P1
    Sup <-->|"Framed NDJSON over stdio"| P2
    Egress -->|"Anti-SSRF + tenant allowlist"| ExtSys
```

## Key Invariants

- **Equal plugin citizenship:** `apps/kernel` never imports `plugins/`; plugins never hold PostgreSQL credentials or direct outbound internet access.
- **One artifact:** identical kernel/runner images deploy as single-tenant air-gap appliances or multi-tenant SaaS clusters.
- **Data isolation:** PostgreSQL `FORCE ROW LEVEL SECURITY` separates tenants; `plerni_plugin_<id>` roles isolate plugin schemas; `t/<tenant>/p/<plugin>/` prefixes isolate S3 bytes.
