# Exception management (Phase 7)

A security exception is temporary, documented risk acceptance for a specific deviation. It is not a substitute for remediation, and a failing check cannot approve it.

## FuelPoint MFA transition

| Record | Purpose |
| --- | --- |
| [Exception policy](exception-policy.md) | Request, scoring, authority, monitoring and closure requirements |
| [EXC-001](EXC-001-fuelpoint-tablet-mfa.md) | Proposed 30-day FuelPoint application MFA exception and session control design |
| [Exception register](exception-register.csv) | Pending request; no fabricated decision or approval |
| [Automation and test plan](exception-automation-and-testing.md) | Future Python/GitHub Actions checks, application session tests and evidence |
| [Synthetic test cases](fixtures/README.md) | Repeatable positive and negative scenarios, not actual approvals |

The original build guide's Roadwise scenario is replaced with FuelPoint for this project, based on the fueling workflow and proposed transition to individually bound FIDO2 security keys. The case does not establish the tablet's MFA capabilities. No actual vendor exception is approved, no system has been changed, and no code or test results are supplied.

[Back to Project Deliverables](../README.md#project-deliverables)
