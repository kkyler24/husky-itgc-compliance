# ITGC-07 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** IT Asset Management lead; Cloud Platform maintains inventory.

**Technology/process:** AWS Config resource inventory; service exports; asset register.

**Frequency:** At creation/change/disposal; monthly reconciliation.

## Procedure

1. Define inventory fields and scope.
2. Discover supported resources and obtain exports for unsupported types/accounts.
3. Map owners and criticality.
4. Reconcile discovery to inventory and scanning register.
5. Assign missing assets and retire stale entries.
6. Sign reconciliation.

## Operating records

Keep the following: Dated inventory, discovery exports, reconciliation, owner certification and discrepancy tickets.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: inventory collection and field completeness/coverage checks; owners and criticality need human validation.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

