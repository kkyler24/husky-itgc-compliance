# AI-11 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** AI Governance decision authority; Safety and Engineering sign-off.

**Technology/process:** Release gate, decision record, validation/risk evidence register.

**Frequency:** Before material development or deployment decision; after material change.

## Procedure

1. Compile inventory/version, intended use and risk register.
2. Attach assessment and validation reports.
3. Confirm outstanding findings and acceptance authority.
4. Convene accountable decision makers.
5. Record go/no-go or conditional action, rationale and approvals.
6. Confirm actual release matches authorized version.

## Operating records

Keep the following: Decision record, validation report, risk register, approval, deployment evidence and follow-up.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: automate presence/timing/version of required approvals and release gating; human decides risk acceptability.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

