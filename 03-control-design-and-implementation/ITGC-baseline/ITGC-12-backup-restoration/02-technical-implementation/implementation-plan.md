# ITGC-12 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Fleet Operations lead; Backup/Platform team.

**Technology/process:** AWS Backup restore testing where supported or controlled snapshot restore; isolated test target.

**Frequency:** Quarterly and after material backup/recovery changes.

## Procedure

1. Inventory recovery points and select representative critical data.
2. Agree recovery targets and reference counts/checksums.
3. Restore to isolated non-production target.
4. Measure elapsed time and recovered data age.
5. Verify completeness and application function.
6. Document results, remediate/retest and safely remove test resources.

## Operating records

Keep the following: Restore job, timestamps, reference checks, recovery metrics, validation signoff and cleanup.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Candidate: AWS Backup restore testing plan/job status where supported and cost-approved; data usability and recovery decisions require verification.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

