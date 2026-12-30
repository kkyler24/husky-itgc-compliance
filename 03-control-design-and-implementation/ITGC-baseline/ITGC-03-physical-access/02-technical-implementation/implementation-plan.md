# ITGC-03 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Fleet Operations; FuelPoint site supervisor.

**Technology/process:** Named attendant identities; vehicle-bound release tablet; time-limited credential and fuel-card custody log (proposed capabilities).

**Frequency:** Each visit; daily reconciliation; quarterly access review.

## Procedure

1. Agree permitted tasks and verify equipment supports identity, expiry and attribution.
2. Register attendants and approved visits.
3. Issue visit-bound access and verify identity at arrival.
4. Log fuel/inspection/release and protect cards.
5. Reconcile logs/card transactions to scheduled visits and investigate discrepancies.
6. Revoke access when personnel leave.

## Operating records

Keep the following: Procedure, authorized roster, visit/release log, credential expiry evidence, card custody and reconciliation records.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Manual priority; automate expiry, transaction mismatch and access-log completeness only once actual equipment/vendor integration is verified. No real vehicle testing.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

