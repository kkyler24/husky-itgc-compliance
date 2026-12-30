# AI-07 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Head of Safety; qualified reviewers independent of frontline development.

**Technology/process:** Independent assessment checklist, reviewer competence/independence record, test report.

**Frequency:** Prior to material release; annual recurring review.

## Procedure

1. Identify qualified reviewer and conflicts.
2. Provide system context, model/data versions, test evidence and risks.
3. Independently review adequacy and limitations.
4. Log findings.
5. Require resolution or accountable acceptance before release decision.
6. Retain assessment.

## Operating records

Keep the following: Reviewer record, assessment report, findings and signoff.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Manual; automate missing signoff/date indicators, not independent assessment.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

