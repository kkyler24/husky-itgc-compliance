# ITGC-05 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Change Management owner; Engineering approvers.

**Technology/process:** Change ticket register; pull requests and protected release process; independent approval.

**Frequency:** Each production change; emergency retrospective review within two business days.

## Procedure

1. Create ticket with scope and risk.
2. Attach test evidence and rollback plan.
3. Obtain independent approvals before deployment.
4. Enforce code branch/release controls where supported.
5. Link deployment event to immutable change record.
6. Validate post-change and close.
7. Review emergency changes.

## Operating records

Keep the following: Ticket, PR review/deployment timestamp, test artifacts, rollback and post-change validation.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: verify required PR approvals/status checks and match deployments to tickets; human evaluates testing adequacy and emergency rationale.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

