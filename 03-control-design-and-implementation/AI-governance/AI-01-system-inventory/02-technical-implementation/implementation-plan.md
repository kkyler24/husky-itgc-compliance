# AI-01 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** AI Engineering lead; GRC registry steward.

**Technology/process:** Model/system inventory using version-controlled register or approved model registry.

**Frequency:** Before deployment/change; monthly reconciliation.

## Procedure

1. Gather systems and model release/deployment lists.
2. Identify supplier components and links to data sources.
3. Populate registry, owners and risk tiers.
4. Reconcile to actual releases and deployed versions.
5. Flag unrecorded entries and restrict release until resolved.
6. Record monthly review.

## Operating records

Keep the following: Registry, deployment export, reconciliation, approval and gap records.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: validate required inventory fields and reconcile identifiers with deployment metadata; human validates intended use and tier.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

