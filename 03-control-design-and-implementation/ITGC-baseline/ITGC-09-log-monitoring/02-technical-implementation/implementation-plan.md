# ITGC-09 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Security Operations lead.

**Technology/process:** CloudTrail, CloudWatch Logs/EventBridge and alert routing; incident queue.

**Frequency:** Continuous alert evaluation; daily review; critical alerts triaged within one hour.

## Procedure

1. Define event catalog with severity and expected response.
2. Configure monitoring and alert routing supported by the source.
3. Test benign approved event or synthetic alert.
4. Review daily queue and missing logs.
5. Assign owner and investigation ticket.
6. Record findings, closure and periodic rule validation.

## Operating records

Keep the following: Alert configuration, test event/notification, timestamped review and incident tickets.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: automate alert/routing checks, detection evidence and overdue triage; people investigate and decide closure.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

