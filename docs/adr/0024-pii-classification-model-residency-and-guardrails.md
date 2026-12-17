# ADR-0024 — Platform-wide PII classification, two-level AI model residency & egress policy, and built-in deterministic guardrails

- **Status:** Proposed · **Date:** 2026-12-17
- **Spec:** [`../specs/2026-10-12-plerni-design.md`](../specs/2026-10-12-plerni-design.md) §1 invariant 10 (CIS-first, 152-FZ posture, local AI providers, air-gap), §5 (tenancy, erasure, crypto-shredding), §8 (AI gateway, PII egress policy, containment), §11 (audit evidence, redaction)
- **Depends on:** [ADR-0008](0008-capability-grants-and-schema-role.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0018](0018-bidirectional-webhooks-and-sync-hook-boundary.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md)
- **Number:** Next integer after 0023.

## Context

Enterprise CIS and global deployments (152-FZ, GDPR, InfoSec audits) need deterministic, auditable answers to three operational questions before enabling AI features over real employee data:

1. **What personal data lives in each table and column?** Without a platform-wide classification vocabulary enforced at schema time, prompt builders, exports, logs, and plugins handle sensitivity ad hoc.
2. **Which AI model/provider is allowed to receive which sensitivity class?** Tenants run mixed AI topologies—self-hosted local models (Ollama/vLLM inside the perimeter), in-country clouds (GigaChat, YandexGPT), and external cloud endpoints—and administrators need explicit per-model and per-operation controls over whether personal data may leave the boundary.
3. **How does the platform prevent off-scope advice and hallucinated internal entities at zero extra LLM cost?** Relying solely on system prompts for legal/medical/HR-restricted topics or ungrounded course/role recommendations fails under adversarial inputs and smaller local models.

This record adopts and hardens the proven three-class PII taxonomy, two-level egress policy, and two-pass deterministic guardrails validated in the predecessor (evidence IDs `ADR-0222` and `ADR-0224`), redesigned natively for Plerni's PostgreSQL-first SQL migrations, equal-citizen plugin schemas, and A2UI 1.0 rendering model.

## Decision

### 1. Three-class platform-wide PII classification (`pii:a` | `pii:b` | `pii:c`)

Every kernel and plugin data field belongs to one semantic sensitivity class (rank `a < b < c`):

| Class | Meaning | Examples | Default handling |
|---|---|---|---|
| **`pii:a`** | Non-identifying product / learning signals | Course titles, skill names, anonymized topics, display locale, public bio/expertise tags | Stored structured; permitted in aggregate analytics and external LLMs by default (subject to provider allowlist). |
| **`pii:b`** | Internal HR / business-sensitive personal data | Employee number, exact org-unit/cost-center ID, performance/assessment ratings, internal mentor notes, budget/compensation fields, ban/moderation reasons | Stored under RLS + RBAC; bulk reads write an audit record (`highestClass`, `rowCount` — never values); excluded from learner/external LLM surfaces unless **both** operation and provider explicitly permit `b` and the call is audited. |
| **`pii:c`** | Directly identifying or high-risk personal data & secrets | **(a) Authorized structured auth/recovery identifiers & encrypted secrets:** account email (`kernel.user_account.email`, spec §6 login/recovery), phone, and recoverable encrypted secrets in `SecretStore`.<br>**(b) Unstructured free text, uploads & pasted credentials:** raw messages/resumes, passport/government IDs, home address, accidental raw secrets/tokens | **(a) Storage protection + output redaction:** stored intact under `FORCE RLS` (and envelope encryption for `SecretStore`) where required by login, recovery, delivery, or signing contracts, protected by per-tenant crypto-shredding/DSAR erasure, and redacted strictly at **log, trace, free-text export, and LLM egress** boundaries (never mangled on DB write).<br>**(b) Parse/write redaction:** redacted at **parse/write** boundaries by the canonical fail-closed redactor (256 KiB cap, RU + EN patterns, default-to-deny on malformed/oversized input); never logged, traced, or sent to external LLM providers. |

*Water-line rule:* a value that can directly identify, contact, or impersonate a natural person outside the platform is at least `pii:b`; a direct contact identifier, government/document ID, or raw credential is `pii:c`.

**PostgreSQL-native annotation + CI driftguard (P1/P2):**
- Every table column in `apps/kernel/sql/*.sql` and plugin SQL migrations declares its classification via standard PostgreSQL column metadata: `COMMENT ON COLUMN <schema>.<table>.<col> IS 'pii:a|b|c — <short note>';`.
- **SQL admission allowlist extension (amending `spec §4.6` & `apps/kernel/src/plugin/fixture-sql.ts`):** extend `fixture-sql.ts` (`RECOGNIZED`) and the P2 SQL admission parser with a narrow allowlist rule permitting `COMMENT ON COLUMN plugin_<id>.<table>.<col> IS '...'` strictly on the plugin's own tables (forbidding comments on foreign schemas, functions, or roles). If `-- pii:a|b|c` DDL tags are also accepted for kernel SQL, they must be parsed prior to comment stripping.
- A **CI PII driftguard** fails migration admission when: (a) a new column lacks a `pii:a|b|c` classification, (b) a `pii:c` column lacks a declared storage/redaction/erasure rule (mode `(a)` structured auth/delivery vs mode `(b)` parse/write redaction), or (c) an AI prompt builder imports `pii:b` fields without an explicit allowlist declaration.
- DSAR export and tenant erasure (spec §5) report `piiClasses` in audit metadata without logging raw values.

### 2. Two-level AI provider residency & PII egress policy (AI Gateway, P3)

1. **Provider residency & destination-bound approval:** every configured AI model/provider record carries:
   - `residency`: `'onprem_local' | 'in_country_cloud' | 'external_cloud'`. Adapter or provider type (e.g., `ollama`, `vllm`, `openai_compatible`) **never** suffices to establish `onprem_local` residency, because a local-capable adapter can target an externally hosted server or proxy. Granting `onprem_local` (or elevating `maxPiiClass` above `'a'`) requires an **operator-approved residency binding** tied to the exact normalized destination (`scheme`, `host`, `port`, and resolved IP/CIDR allowlist enforced via `HttpEgressPort` DNS-pinning and redirect-disabled rules from [ADR-0018](0018-bidirectional-webhooks-and-sync-hook-boundary.md)) with human step-up confirmation. **Any mutation to the provider's configured `endpointUrl` atomically invalidates the residency approval, resets `maxPiiClass` to `'a'`, and fails closed on elevated routes** until the new destination is explicitly re-approved and audited.
   - `maxPiiClass`: `'a' | 'b'` (default `'a'`, configurable per model in Admin UI, audited via `config.ai.pii_policy.model_change`). `pii:c` is never a permitted default for external providers; only destination-approved `onprem_local` endpoints may opt in to higher ceilings under explicit compliance sign-off.
2. **Per-operation ceiling + tenant narrowing:** every AI operation registered in the gateway (`copilot_turn`, `catalog_search`, `embedding`, `goal_proposal`, `assessment_summary`, …) declares a hardcoded code ceiling `operationCodeMaxClass`. Tenant admins may only **narrow** it (`operationMaxClass = min(codeDefault, tenantOverride)`), never widen above the code ceiling.
3. **Effective egress ceiling formula:**
   ```text
   effectiveMaxClass = min(operationMaxClass, providerMaxClass)
   ```
4. **Provenance-first prompt block tagging + fail-closed redactor backstop:**
   - Every prompt builder attaches explicit `piiClass` provenance metadata to each block (`catalog/RAG -> a`, `hr_profile/directory -> b`, `raw_user_input / uploaded_text -> c-suspect`), because class depends on semantics, not regex alone.
   - At the **single AI Gateway egress chokepoint**, the canonical Class-C redactor runs as a fail-closed backstop on free-text blocks to catch leaked identifiers in lower-tagged blocks.
5. **Enforcement mode (`block` vs `warn`, fail-closed globally by default):**
   - Tenant/deployment setting `ai.egress.enforcement` (`'block' | 'warn'`): **defaults to `'block'` (fail-closed) across ALL deployment profiles** (air-gap, regulated, and standard SaaS).
   - Opt-in `'warn'` mode (enabled only by an audited tenant-admin decision during staged rollout) applies **exclusively to `pii:b` over-ceiling calls** (recording `ai.pii.egress_warned` in audit without raw values). **`pii:c` transmission to any external LLM provider is ALWAYS fail-closed (`403 FORBIDDEN`, `ai.pii.egress_blocked`), even when `ai.egress.enforcement = 'warn'`.**
   - Under `'block'`, any `highestClass > effectiveMaxClass` refuses the call with `FORBIDDEN` + actionable `next_step` and writes `ai.pii.egress_blocked` to audit (operation, provider, highestClass, block kinds — never raw payloads). The gateway **never silently drops** context blocks to produce a degraded hidden answer (honesty over polish, Principle 2).
   - Every allowed `pii:b` egress is audited (`ai.pii.egress_allowed`, metadata only).
6. **Outbound webhook parity (honest reservation):** outbound webhook subscriptions (`ADR-0018`) reserve `maxPiiClass` as a read-only field (default `'a'`) until payload-level PII gating lands in the `webhooks` plugin—never rendered as an active toggle while unenforced.

### 3. Built-in deterministic AI guardrails & server-built `RefusalCard` (P3)

To keep guardrails fast, auditable, and reliable even on local 8B–32B models, the AI Gateway enforces a **two-pass deterministic guardrail layer** around LLM turns:

1. **Pre-pass (`applyScopePolicy` — zero LLM cost):** deterministic rules/intent classifier evaluated *before* calling the LLM against configurable off-scope categories (e.g., legal/labor-law advice, medical/psychological crisis, restricted HR compensation/dismissal topics — extensible per plugin/tenant via manifest policy). Off-scope prompts short-circuit before incurring token cost or sending data to a provider.
2. **Post-pass (`verifyResponseGrounding`):** validates that entity references, IDs, and titles cited in the assistant's response exist in the turn's authorized MCP/RAG context (closing hallucinated courses, roles, links, or policies). Ungrounded references trigger a deterministic `no_source` refusal rather than presenting invented facts.
3. **Server-constructed `RefusalCard` (A2UI 1.0 Macro-Template `ui.show_refusal`, ADR-0016):**
   - Built purely server-side from a typed `RefusalEnvelope` (`reason`, `redirect`, `headlineKey`, `messageKey`, `ctaLabelKey`, `ctaTarget: { routeId: string; params?: Record<string, string> } | null`) — never from LLM-generated prose or raw URLs, and **immune to agent `updateDataModel` mutations** (matching `ProposalCard`, ADR-0016).
   - `ctaTarget` resolves strictly against the actor's `NavigationRegistry` (ADR-0017; or `null`, in which case the CTA button is omitted to prevent dead CTAs per Principle 2).
   - Triggered guardrails are logged in audit/telemetry by `reason` (without raw PII) so admins can tune policies safely.

## Consequences

- Plerni enforces 152-FZ / GDPR data minimization and LLM sub-processor governance structurally across the database schema, plugin manifests, AI Gateway, and UI—without relying on prompts.
- Administrators can run hybrid AI setups (e.g., external frontier model restricted to `pii:a` catalog authoring alongside an on-prem local model permitted for `pii:b` employee development guidance) with audited enforcement.
- Guardrails work identically across frontier and 8B–32B local CIS models with zero extra pre-pass LLM latency.

## Flip conditions

- If regulated deployments require application-layer column encryption for specific `pii:b` columns (beyond PostgreSQL RLS + per-tenant DEK storage encryption), add envelope encryption per column in a follow-up ADR using the kernel secret store (`K9`) without altering the `pii:a|b|c` taxonomy.
- Optional async shadow assurance hooks (such as an off-hot-path LLM-as-judge over already-gated text or a customer external policy webhook via `HttpEgressPort`) may tighten—never loosen—the deterministic gate and require a separate ADR if ever requested.

## Sources

Distilled and redesigned for Plerni on 2026-12-17.

- Predecessor empirical evidence IDs: `ADR-0222` (three-class PII taxonomy & schema annotations), `ADR-0224` (two-level provider × operation PII egress policy & provenance tagging), and deterministic two-pass scope/grounding guardrails (rewritten natively for Plerni per AGENTS.md §0).
- [ADR-0008](0008-capability-grants-and-schema-role.md), [ADR-0013](0013-p1-human-commit-boundary.md), [ADR-0016](0016-unified-declarative-ui-a2ui-bdui.md), [ADR-0017](0017-persistent-copilot-rail-and-screen-handles.md), [ADR-0018](0018-bidirectional-webhooks-and-sync-hook-boundary.md), [ADR-0020](0020-enterprise-scale-10k-to-1m-and-infosec-seams.md).
