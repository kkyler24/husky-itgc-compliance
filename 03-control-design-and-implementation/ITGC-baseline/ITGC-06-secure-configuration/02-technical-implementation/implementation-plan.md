# ITGC-06 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Cloud Platform lead; Security approves baseline.

**Technology/process:** Approved baseline, Terraform, AWS Config for supported resources.

**Frequency:** At provisioning/change; weekly drift checks; annual baseline review.

## Procedure

1. Identify resources and approved security parameters.
2. Record baseline and acceptance owner.
3. Configure through reviewed change.
4. Compare actual supported configuration to declared configuration.
5. Review and triage discrepancies.
6. Verify remediation and retain evidence.

## Operating records

Keep the following: Baseline version/approval, inventory, plan or Config results, ticket, retest.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: Terraform plan drift on managed resources and AWS Config rules; no drift claim for unmanaged assets or object-level settings.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

