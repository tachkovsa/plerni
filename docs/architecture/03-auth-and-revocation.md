# 03 — Authentication, Sessions & Revocation

Implemented in `apps/kernel/src/identity/` (`bootstrap.ts`, `login.ts`, `session.ts`, `disable.ts`, `principal.ts`, `rescue.ts`) and `apps/kernel/sql/0005_local_identity.sql`, `0011_service_principals.sql` ([ADR-0013](../adr/0013-p1-human-commit-boundary.md), [ADR-0017](../adr/0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0019](../adr/0019-p1-foundation-transport-kysely-and-ci-alignment.md)).

```mermaid
sequenceDiagram
    participant Admin as Tenant Admin
    participant Kernel as Kernel Identity Service
    participant PG as PostgreSQL (Revocation Authority)
    participant Valkey as Valkey (Freshness Hint Only)
    participant User as Disabled User Session

    Admin->>Kernel: Disable user (admin session, per-request PG check)
    Kernel->>PG: BEGIN (withTenant)
    Kernel->>PG: SET disabled_at = clock_timestamp(), revocation_epoch = revocation_epoch + 1
    Kernel->>PG: Revoke all active rows in kernel.session
    Kernel->>PG: INSERT audit record + NOTIFY plerni_identity
    Kernel->>PG: COMMIT
    PG-->>Kernel: LISTEN plerni_identity wake-up (K16 / P3 target)
    Kernel->>Valkey: Publish invalidation fan-out & close active SSE streams (K16 / P3 target)

    User->>Kernel: Request with previously issued opaque token
    Note over Kernel: Valkey cache can shorten access, never authorize (spec §6)
    Kernel->>PG: Verify session token_hash, revoked_at IS NULL, user.disabled_at IS NULL, epoch match
    PG-->>Kernel: Rejected (revoked / epoch mismatch)
    Kernel-->>User: 401 UNAUTHENTICATED + actionable next_step
```

## Credential & Action-Class Boundaries

- **PostgreSQL is the sole revocation authority:** restoring a stale Valkey snapshot cannot resurrect a revoked session; backup restores bump `restore_epoch` (`K24`), invalidating all pre-restore sessions and service credentials.
- **Action classification (`ADR-0013`):** service principals (`K5`) authenticate for `routine` routes within their declared grant scope and receive `403 FORBIDDEN` on `sensitive` and `destructive` routes.
- **High-risk human step-up (`ADR-0017`):** `destructive` and critical `sensitive` confirmations bind a single-use WebAuthn/FIDO2 assertion to the exact `actionHash` (blocking OS-level video CUA hijacking).
