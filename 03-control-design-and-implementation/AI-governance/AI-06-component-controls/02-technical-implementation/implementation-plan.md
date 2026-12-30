# AI-06 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** AI Engineering lead; Security and Safety.

**Technology/process:** Component-control matrix, validation records, requirements tracker.

**Frequency:** Before integration/release; after material change.

## Procedure

1. Take AI-05 risks and internal component risks.
2. Identify safeguards and responsible teams.
3. Document risk-to-control relationships, intended test and evidence.
4. Identify unsupported or missing safeguards.
5. Obtain review and track mitigation before release.

## Operating records

Keep the following: Component risk/control matrix, requirement and validation links, gap/decision log.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: automate orphan-risk/missing evidence checks; human judges adequacy.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

