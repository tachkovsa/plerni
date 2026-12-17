## What

<!-- One paragraph: what changes and why. Link the spec section, ADR, or issue. -->

## Verification

<!-- Principle 19: "done" starts verification. Link CI artifacts and observed output on the exact HEAD SHA (ADR-0022). -->
- [ ] I ran the changed path and observed the result (paste evidence: commands, output, revision)
- [ ] Role-chain walkthrough, demo-seed update, and user-guide screenshots added/updated for any user-facing feature (spec §12, ADR-0023)
- [ ] Behavior-changing PR → docs & `docs/architecture/` updated in the same change (or explicit `Docs-impact: none` rationale)

## TEST-AMENDMENT (if any)

<!-- Required if any frozen [AC-*] test expectation changed: `TEST-AMENDMENT: <AC-ID> | reason | old -> new`. Otherwise `None`. -->
None

## Spotted Bugs & Ownership

<!-- Principle 20 (ADR-0022): every defect spotted during work/review is either fixed in-PR with a regression test or filed as a sanitized GitHub issue (`#NNN`). Never silence or leave unowned TODOs. -->
None observed during falsification pass.

## Risk

- [ ] Low risk — observed verification only
- [ ] High risk (authz, tenancy, crypto, plugin admission, migrations, CI/gates, release credentials, policy) → review receipt covering the current revision is linked (reviewer role, evidence ID)

## Compliance

- [ ] No secrets, personal data, third-party confidential info, or private tooling/model identities in the diff or metadata (AGENTS.md §0)
- [ ] Substantial AI-generated content carries `AI-assisted: yes` (human DCO sign-off is not required at the current stage)
- [ ] New SDK capability or trust boundary → ADR linked

---

AI-assisted: yes
