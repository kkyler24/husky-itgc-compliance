# ITGC-09 | Control test plan

**Result:** NOT TESTED. No execution, evidence or residual-risk reduction is claimed.

**Criteria:** [Approved project objective and proposed specification](../01-control-design/README.md). Confirm proposed requirements with the control owner before execution.

## Design effectiveness

Inspect the approved rule, scope, roles, frequency, dependencies, exception path and implementation procedure. Walk through one representative scenario with the proposed operator or in the lab; identify missing requirements or unsupported technology. Record conclusions and unresolved design gaps separately from operating results.

## Implementation and operating effectiveness

**Population and sample:** All alert rules and simulated alerts in lab; production all critical alerts plus risk-based routine alerts and daily review records. For production, define the period, prove population completeness and document sample selection and rationale. A single lab execution is point-in-time, not full-period assurance.

1. Obtain the scoped population and operating records directly from the designated sources, record time/period and reconcile completeness.
2. For selected items, inspect whether the required actions occurred, their timestamps and responsible approvers; corroborate using independent system/event records wherever available. Use the steps in the [implementation procedure](../02-technical-implementation/implementation-plan.md) as the walkthrough criteria.
3. Compare the observed result to the pass criteria below. Record the evidence reference and observed value; do not assume missing evidence is compliant.
4. When safe, validate a negative scenario using a permitted isolated lab or clearly labeled synthetic record; do not compromise real resources or operational safety. Expected rejection/detection is a passing negative test.
5. Document deviations in the [findings register](../../../../05-audit-and-reporting/findings-register.csv); retest after remediation using new evidence, retaining original results.

**PASS:** Required rules route correctly; daily reviews evidenced; sampled critical alerts triaged within deadline and investigation/closure recorded; missing source logs not a pass.

**FAIL:** Evidence shows the defined criteria are not met, and no verified, applicable approved exception covers the deviation. Record the specific failed criterion and evidence.

**INCONCLUSIVE:** Required evidence, scope, source access, or population completeness is missing. A verified exception is reported separately, not silently converted to PASS.

**Evidence:** Alert configuration, test event/notification, timestamped review and incident tickets.

## Results record

| Test ID | Period / UTC time | Population / sample | Actual result | Status | Evidence | Finding / exception | Tester / reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ITGC-09-T01 | Pending | Pending | Not executed | NOT TESTED | Pending | Pending | Pending |

[Control test register](../../../../05-audit-and-reporting/control-test-register.csv) · [Control design](../01-control-design/README.md)

