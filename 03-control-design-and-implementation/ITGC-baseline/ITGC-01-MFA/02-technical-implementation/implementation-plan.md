# ITGC-01 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** IAM lead (proposed); Security Operations reviews events.

**Technology/process:** AWS IAM Identity Center (native directory), IAM, CloudTrail.

**Frequency:** Every new sign-in; daily event review; weekly and after relevant changes configuration checks.

## Procedure

1. Inventory sign-in routes.
2. Enable always-on MFA and mandatory device self-enrollment in Identity Center.
3. Verify alternate AWS direct sign-in routes and application federation separately.
4. Independently inspect active human IAM/root MFA.
5. Review authentication events daily, investigate potential violations and document weekly configuration checks.

## Operating records

Keep the following: Identity Center settings, sign-in challenge/verification and completed sign-in events, scope inventory, daily review, weekly checks.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Primary: MFA configuration and authentication evidence checks; validate sign-in behavior separately. FuelPoint exception is scoped to its application, not an AWS MFA bypass.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

## Approved build scope

FuelPoint tablet authentication has a separately scoped proposed application baseline extension and [EXC-001](../../../../04-exception-management/EXC-001-fuelpoint-tablet-mfa.md). It does not waive AWS IAM Identity Center, IAM/root, or customer portal MFA. No exception is active before approval.
