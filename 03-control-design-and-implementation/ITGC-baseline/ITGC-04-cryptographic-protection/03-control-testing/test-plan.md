# ITGC-04 | Control test plan

**Result:** NOT TESTED. No execution, evidence or residual-risk reduction is claimed.

**Criteria:** [Approved project objective and proposed specification](../01-control-design/README.md). Confirm proposed requirements with the control owner before execution.

## Design effectiveness

Inspect the approved rule, scope, roles, frequency, dependencies, exception path and implementation procedure. Walk through one representative scenario with the proposed operator or in the lab; identify missing requirements or unsupported technology. Record conclusions and unresolved design gaps separately from operating results.

## Implementation and operating effectiveness

**Population and sample:** All lab buckets and synthetic objects; production all in-scope inventory rows incl applicable versions; inspect high-risk objects. For production, define the period, prove population completeness and document sample selection and rationale. A single lab execution is point-in-time, not full-period assurance.

1. Obtain the scoped population and operating records directly from the designated sources, record time/period and reconcile completeness.
2. For selected items, inspect whether the required actions occurred, their timestamps and responsible approvers; corroborate using independent system/event records wherever available. Use the steps in the [implementation procedure](../02-technical-implementation/implementation-plan.md) as the walkthrough criteria.
3. Compare the observed result to the pass criteria below. Record the evidence reference and observed value; do not assume missing evidence is compliant.
4. When safe, validate a negative scenario using a permitted isolated lab or clearly labeled synthetic record; do not compromise real resources or operational safety. Expected rejection/detection is a passing negative test.
5. Document deviations in the [findings register](../../../../05-audit-and-reporting/findings-register.csv); retest after remediation using new evidence, retaining original results.

**PASS:** Approved default encryption enabled and all in-scope object/versions have acceptable encryption status. Verified applicable exceptions are reported separately. Unknown/missing metadata is inconclusive; default alone is insufficient.

**FAIL:** Evidence shows the defined criteria are not met, and no verified, applicable approved exception covers the deviation. Record the specific failed criterion and evidence.

**INCONCLUSIVE:** Required evidence, scope, source access, or population completeness is missing. A verified exception is reported separately, not silently converted to PASS.

**Evidence:** Bucket settings, inventory metadata and completeness reconciliation, signed remediation record, post-remediation inventory.

## Planned lab scenarios

| Test case | Procedure | Expected result |
| --- | --- | --- |
| ENC-01 | Inspect default encryption on each scoped lab bucket. | Approved encryption mode configured for all tested buckets. |
| ENC-02 | Check object-level encryption metadata for authorized synthetic lab objects; record object/version scope. | Every tested object shows approved encryption status; unknown metadata is inconclusive. |
| ENC-03 | Use a labeled fixture representing a legacy unencrypted object; do not claim it was created in AWS now. | Rule detects unencrypted status despite default encryption; fixture clearly labeled. |
| ENC-04 | Verify reconciliation to object inventory and retest corrected fixture or supported real lab remediation. | Coverage recorded and status supports pass for actual lab scope; fixture result remains simulation. |

No actual outcomes are populated. Record each executed scenario separately in results.csv and retain its evidence.

## Results record

| Test ID | Period / UTC time | Population / sample | Actual result | Status | Evidence | Finding / exception | Tester / reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ITGC-04-T01 | Pending | Pending | Not executed | NOT TESTED | Pending | Pending | Pending |

[Control test register](../../../../05-audit-and-reporting/control-test-register.csv) · [Control design](../01-control-design/README.md)

## Approved build scope

Automate bucket default configuration plus independent object/version metadata checks; keep legacy unencrypted fixtures distinct from live S3. Retain evidence of failure, approved change, and retest. Missing object metadata is inconclusive. No exception counted as PASS.
