# ITGC-01 | Control test plan

**Result:** NOT TESTED. No execution, evidence or residual-risk reduction is claimed.

**Criteria:** [Approved project objective and proposed specification](../01-control-design/README.md). Confirm proposed requirements with the control owner before execution.

## Design effectiveness

Inspect the approved rule, scope, roles, frequency, dependencies, exception path and implementation procedure. Walk through one representative scenario with the proposed operator or in the lab; identify missing requirements or unsupported technology. Record conclusions and unresolved design gaps separately from operating results.

## Implementation and operating effectiveness

**Population and sample:** All lab sign-in routes and test identities; production inventory plus risk-based event sample across period. For production, define the period, prove population completeness and document sample selection and rationale. A single lab execution is point-in-time, not full-period assurance.

1. Obtain the scoped population and operating records directly from the designated sources, record time/period and reconcile completeness.
2. For selected items, inspect whether the required actions occurred, their timestamps and responsible approvers; corroborate using independent system/event records wherever available. Use the steps in the [implementation procedure](../02-technical-implementation/implementation-plan.md) as the walkthrough criteria.
3. Compare the observed result to the pass criteria below. Record the evidence reference and observed value; do not assume missing evidence is compliant.
4. When safe, validate a negative scenario using a permitted isolated lab or clearly labeled synthetic record; do not compromise real resources or operational safety. Expected rejection/detection is a passing negative test.
5. Document deviations in the [findings register](../../../../05-audit-and-reporting/findings-register.csv); retest after remediation using new evidence, retaining original results.

**PASS:** All scoped new sign-ins require MFA; incomplete challenges deny protected access; enrollment required before access; direct human IAM/root active credentials have MFA; reviews are evidenced.

**FAIL:** Evidence shows the defined criteria are not met, and no verified, applicable approved exception covers the deviation. Record the specific failed criterion and evidence.

**INCONCLUSIVE:** Required evidence, scope, source access, or population completeness is missing. A verified exception is reported separately, not silently converted to PASS.

**Evidence:** Identity Center settings, sign-in challenge/verification and completed sign-in events, scope inventory, daily review, weekly checks.

## Planned lab scenarios

| Test case | Procedure | Expected result |
| --- | --- | --- |
| MFA-01 | Enrolled lab user performs a new sign-in with approved MFA. | Successful sign-in has corroborating verified authentication factors and matching event sequence. |
| MFA-02 | An authorized unenrolled lab user starts a new sign-in. | Device enrollment is required before protected access; evidence distinguishes enrollment from subsequent sign-ins. |
| MFA-03 | Stop or fail the MFA challenge in a safe lab session. | Access denied; challenge/verification evidence supports the negative test. Do not treat absence of logs alone as proof. |
| MFA-04 | Review native Identity Center settings and direct human IAM/root credential coverage separately. | Always-on and mandatory enrollment configured; applicable direct sign-ins have MFA; no unsupported direct Terraform MFA drift claim. |
| MFA-05 | Evaluate a clearly labeled synthetic password-only success event or an authorized lab-only test fixture. | Detection reports violation; no production weakening or fabricated AWS result. |
| MFA-06 | Review logs from the agreed interval and weekly configuration review record. | Coverage and timestamps established; human investigation/escalation recorded where applicable. |

No actual outcomes are populated. Record each executed scenario separately in results.csv and retain its evidence.

## Results record

| Test ID | Period / UTC time | Population / sample | Actual result | Status | Evidence | Finding / exception | Tester / reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ITGC-01-T01 | Pending | Pending | Not executed | NOT TESTED | Pending | Pending | Pending |

[Control test register](../../../../05-audit-and-reporting/control-test-register.csv) · [Control design](../01-control-design/README.md)

## Approved build scope

FuelPoint tablet authentication has a separately scoped proposed application baseline extension and [EXC-001](../../../../04-exception-management/EXC-001-fuelpoint-tablet-mfa.md). It does not waive AWS IAM Identity Center, IAM/root, or customer portal MFA. No exception is active before approval.
