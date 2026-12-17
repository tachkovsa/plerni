# 04 — Outbox Log, Leaderless Relays & `pg-boss` Jobs

Implemented in `apps/kernel/src/bus/` (`append.ts`, `deliver.ts`, `relay.ts`, `listen.ts`, `retain.ts`, `job-handoff.ts`, `job-run.ts`) and `apps/kernel/sql/0004_outbox_relay.sql`, `0008_job_handoff.sql` ([ADR-0003](../adr/0003-outbox-pgboss.md), [ADR-0009](../adr/0009-leaderless-replica-log.md)).

```mermaid
sequenceDiagram
    participant Writer as Business Tx (WorkUnit / Kernel)
    participant PG as PostgreSQL (kernel.outbox & job_dispatch)
    participant Relay as Competing Relay Workers (No Leader)
    participant Boss as pg-boss (pooled claim + reserved heartbeat)

    Writer->>PG: BEGIN → lock aggregate FOR UPDATE → bump aggregate_version
    Writer->>PG: INSERT kernel.outbox (seq = nextval, created_at = clock_timestamp())
    opt Async job intent
        Writer->>PG: INSERT kernel.job_dispatch (same transaction)
    end
    Writer->>PG: NOTIFY plerni_outbox (zero-payload hint) + COMMIT

    par Ordered event delivery (10s lagging horizon)
        Relay->>PG: Compute safe_point = max(seq) where created_at <= clock_timestamp() - 10s
        Relay->>PG: Claim subscription row FOR UPDATE SKIP LOCKED
        Relay->>PG: Fetch seq > last_seq AND seq <= safe_point (skips rolled-back gaps)
        Relay->>PG: Transactional inbox: UNIQUE(subscription, seq) + effects + advance cursor
    and Unordered job handoff & fenced execution (no 10s wait)
        Relay->>PG: Single tx: claim job_dispatch → enqueue pg-boss job → mark dispatched
        Boss->>PG: Worker claims job (SKIP LOCKED) + renews heartbeat on reserved direct conn
        Note over Boss: Lease expiry + missed heartbeat triggers sweeper reclaim<br/>Stale fencing token updates 0 rows
    end
```

## Operational Properties

- **No global sequence lock:** concurrent writers on distinct aggregates never block each other; per-aggregate ordering is carried by `aggregate_version`.
- **Polling is the correctness net:** dedicated unpooled `LISTEN` is a wake-up hint only; ~1 s polling guarantees delivery even if the listener drops.
- **Version safety (`R5.3`):** unknown payload major versions park the subscription without advancing `last_seq` or deleting retained rows.
