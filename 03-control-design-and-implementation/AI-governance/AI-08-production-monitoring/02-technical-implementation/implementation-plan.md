# AI-08 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** AI Operations lead; Safety oversees thresholds.

**Technology/process:** Model telemetry and incident queue (existing vendor/platform not established).

**Frequency:** Continuous where feasible; daily alert review; after deployment changes.

## Procedure

1. Agree approved indicators, limits and monitoring coverage per model.
2. Establish telemetry and alert routing in safe test environment.
3. Map events to versions.
4. Review alerts and missing data.
5. Investigate excursions and escalate per Safety.
6. Track corrective actions and verify recovery.

## Operating records

Keep the following: Versioned metric definitions, telemetry coverage, alert/investigation records, threshold approvals.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: automate coverage and threshold alerts from approved telemetry; no actual truck telemetry or ML performance assumed.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

