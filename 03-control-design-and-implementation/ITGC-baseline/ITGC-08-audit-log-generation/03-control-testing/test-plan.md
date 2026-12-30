# ITGC-08 | Control test plan

**Result:** NOT TESTED. No execution, evidence or residual-risk reduction is claimed.

**Criteria:** [Approved project objective and proposed specification](../01-control-design/README.md). Confirm proposed requirements with the control owner before execution.

## Design effectiveness

Inspect the approved rule, scope, roles, frequency, dependencies, exception path and implementation procedure. Walk through one representative scenario with the proposed operator or in the lab; identify missing requirements or unsupported technology. Record conclusions and unresolved design gaps separately from operating results.

## Implementation and operating effectiveness

**Population and sample:** All in-scope accounts/regions and required event classes; all lab regions. For production, define the period, prove population completeness and document sample selection and rationale. A single lab execution is point-in-time, not full-period assurance.

1. Obtain the scoped population and operating records directly from the designated sources, record time/period and reconcile completeness.
2. For selected items, inspect whether the required actions occurred, their timestamps and responsible approvers; corroborate using independent system/event records wherever available. Use the steps in the [implementation procedure](../02-technical-implementation/implementation-plan.md) as the walkthrough criteria.
3. Compare the observed result to the pass criteria below. Record the evidence reference and observed value; do not assume missing evidence is compliant.
4. When safe, validate a negative scenario using a permitted isolated lab or clearly labeled synthetic record; do not compromise real resources or operational safety. Expected rejection/detection is a passing negative test.
5. Document deviations in the [findings register](../../../../05-audit-and-reporting/findings-register.csv); retest after remediation using new evidence, retaining original results.

**PASS:** Trail operating, required event selectors and log validation configured; evidence of delivered events across scope; errors/gaps triaged; missing data is inconclusive.

**FAIL:** Evidence shows the defined criteria are not met, and no verified, applicable approved exception covers the deviation. Record the specific failed criterion and evidence.

**INCONCLUSIVE:** Required evidence, scope, source access, or population completeness is missing. A verified exception is reported separately, not silently converted to PASS.

**Evidence:** Trail settings, region/account inventory, status, event selectors, sanitized sample events and daily review record.

## Planned lab scenarios

| Test case | Procedure | Expected result |
| --- | --- | --- |
| LOG-01 | Inspect all scoped lab regions, trail status, management event selectors and log file validation. | Configured scope matches enabled region inventory; trail logging is active; selectors and validation as required. |
| LOG-02 | Generate an authorized harmless management operation in each lab region and find its delivered event. | Each region's expected operation is present and attributable; time and region match. |
| LOG-03 | Evaluate a distinct isolated test-trail configuration or labeled fixture with a missing region or delivery error. | Check reports FAIL for missing coverage or INCONCLUSIVE for collection failure, not an automatic pass. |
| LOG-04 | After approved lab correction, rerun configuration and event coverage tests. | Fresh evidence verifies correction; initial result preserved. |

No actual outcomes are populated. Record each executed scenario separately in results.csv and retain its evidence.

## Results record

| Test ID | Period / UTC time | Population / sample | Actual result | Status | Evidence | Finding / exception | Tester / reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ITGC-08-T01 | Pending | Pending | Not executed | NOT TESTED | Pending | Pending | Pending |

[Control test register](../../../../05-audit-and-reporting/control-test-register.csv) · [Control design](../01-control-design/README.md)

## Approved build scope

Native CloudTrail event history is enabled by default for 90 days of management events per region/account; it does not prove full coverage, data events, or long-term retention. Inspect configured trails and delivery against requirements; use read-only evidence collection for the selected controls. No standalone Terraform CloudTrail automation build. [AWS documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html).
