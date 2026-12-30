# ITGC-08 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Cloud Platform lead; Security approves scope.

**Technology/process:** AWS CloudTrail multi-Region trail, restricted S3 log destination, log validation.

**Frequency:** Continuous; daily delivery/status review; after changes.

## Procedure

1. Confirm accounts and enabled regions.
2. Document required event selectors and retention.
3. Create or verify multi-region trail and secure destination, restrict deletion and enable validation.
4. Verify logging status.
5. Generate authorized benign management event in each lab region and locate delivered records.
6. Record gaps and investigate.

## Operating records

Keep the following: Trail settings, region/account inventory, status, event selectors, sanitized sample events and daily review record.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Supporting: native CloudTrail collection and evidence export for MFA and logging; manually verify required coverage, selectors, delivery and retention. No separate infrastructure automation build.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

## Approved build scope

Native CloudTrail event history is enabled by default for 90 days of management events per region/account; it does not prove full coverage, data events, or long-term retention. Inspect configured trails and delivery against requirements; use read-only evidence collection for the selected controls. No standalone Terraform CloudTrail automation build. [AWS documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html).
