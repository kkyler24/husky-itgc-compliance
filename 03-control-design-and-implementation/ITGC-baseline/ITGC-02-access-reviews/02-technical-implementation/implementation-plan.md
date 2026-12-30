# ITGC-02 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** IAM lead; application/data owners certify.

**Technology/process:** IAM Identity Center assignments, IAM/account and application exports; access review register.

**Frequency:** Quarterly; reassess on role change or termination; high-risk removals promptly.

## Procedure

1. Export current users, groups, roles and application permissions.
2. Reconcile to personnel and contract status.
3. System owners record retain/remove decisions with rationale.
4. IAM removes or adjusts access and captures confirmation.
5. Escalate overdue items to Security and record review completion.

## Operating records

Keep the following: Dated entitlement export, HR/contract reconciliation, owner certification, removal ticket and post-change export.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Primary: compare prior/current actual entitlements with independently approved entitlements and owner recertification; report changes, mismatches and overdue remediation. Human approval is mandatory.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

## Approved build scope

The primary automation uses labeled synthetic identity, approved entitlement, prior actual and current actual snapshots. Normalize identity, scope, permission and source (direct/group); resolve effective grants and compare current actual to approved baseline and prior actual. Flag unexpected, missing, newly granted, removed, terminated-user and stale approval records. Owner decisions and remediation sign-off remain human; missing evidence is inconclusive and no script grants or revokes access. See [fixtures](../03-control-testing/fixtures/README.md) from the design/implementation directory.
