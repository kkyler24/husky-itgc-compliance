# ITGC-04 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** Cloud Platform lead; data owners approve key/treatment requirements.

**Technology/process:** S3 default encryption and S3 Inventory encryption metadata; S3 Batch Operations or approved copy/remediation process.

**Frequency:** All writes; monthly object-level inventory review and after configuration changes.

## Procedure

1. Inventory buckets, classify data and select approved SSE-S3 or SSE-KMS as appropriate.
2. Verify bucket settings and access/key policy.
3. Obtain S3 Inventory with encryption status and version coverage or inspect object metadata.
4. Preserve originals and plan remediation considering retention/versioning.
5. Validate encrypted copies and reconcile inventory.
6. Record exceptions and evidence.

## Operating records

Keep the following: Bucket settings, inventory metadata and completeness reconciliation, signed remediation record, post-remediation inventory.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Primary: verify bucket default settings and object/version encryption evidence independently. Use labeled legacy fixture for negative tests; no actual unencrypted new S3 upload.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

## Approved build scope

Automate bucket default configuration plus independent object/version metadata checks; keep legacy unencrypted fixtures distinct from live S3. Retain evidence of failure, approved change, and retest. Missing object metadata is inconclusive. No exception counted as PASS.
