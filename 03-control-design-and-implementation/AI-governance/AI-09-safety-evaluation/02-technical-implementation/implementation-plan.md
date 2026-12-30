# AI-09 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Head of Safety; independent validation team.

**Technology/process:** Approved safety evaluation plan, representative simulation/test harness, evidence register.

**Frequency:** Before deployment/material change; recurring annual review.

## Procedure

1. Define intended operating conditions, hazards and acceptance thresholds with qualified safety experts.
2. Identify representative normal, edge and failure scenarios.
3. Run authorized offline simulation or obtain qualified test evidence.
4. Assess results against agreed criteria and limitations.
5. Record findings, decision and retest.

## Operating records

Keep the following: Safety test plan, traceable scenarios/results, hazard log, reviewer approval and retest.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Manual safety judgment; automate results ingestion/threshold checks only for validated test harness. No road tests or claims of product safety compliance.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

