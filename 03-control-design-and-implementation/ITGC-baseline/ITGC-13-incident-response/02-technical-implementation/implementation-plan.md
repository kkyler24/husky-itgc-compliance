# ITGC-13 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Security Incident Response lead; relevant business and Safety leads.

**Technology/process:** Version-controlled documentation, contact roster, incident exercise log.

**Frequency:** Annual review and exercise; after significant incident/change; monthly actions review.

## Procedure

1. Reconcile contacts and responsibilities with HR/department owners.
2. Update response plan and obtain approval.
3. Schedule tabletop with realistic non-live scenario.
4. Record objectives and actions, exercise decisions and lessons.
5. Assign corrective actions and verify closure.
6. Maintain policy review record.

## Operating records

Keep the following: IRP version, contact verification, exercise agenda/transcript summary, after-action report, action log.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Supporting: review-due reminders and overdue document/exercise/action tracking; plan maintenance, exercises and approval remain human-led.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

## Approved build scope

Automate checks of documented next review dates, upcoming reminders (30 days), missing review approvals, overdue exercise/corrective action deadlines, and output follow-up owners. Do not approve a policy, conduct an exercise, or infer preparedness from a reminder. [Synthetic date fixtures](../03-control-testing/fixtures/README.md).
