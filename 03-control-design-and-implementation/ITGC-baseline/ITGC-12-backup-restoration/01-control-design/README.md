# ITGC-12 | Backup restoration testing

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST CP-9(2) |
| **Control type** | Corrective assurance/detective |
| **Proposed technology/process** | AWS Backup restore testing where supported or controlled snapshot restore; isolated test target |
| **Control objective** | Restore a sample of backed-up data to verify that it can be recovered. |
| **Proposed control requirements** | Husky Engines shall conduct documented restoration tests for Fleet Operations at least quarterly and after material changes. Each test shall validate completeness and usability against approved recovery objectives, record actual RTO/RPO measurements, correct failures and retest; recovery objectives shall be agreed with business owners before testing. |
| **Proposed control owner** | Fleet Operations lead; Backup/Platform team |
| **Scope** | Fleet Operations backups and designated data/systems; approved RTO/RPO |
| **Frequency** | Quarterly and after material backup/recovery changes |
| **Expected evidence** | Restore job, timestamps, reference checks, recovery metrics, validation signoff and cleanup |

## Associated risk

### RC-05: Untested backup recovery

**Inherent risk:** **12/25 · High**  
**Registered risk owner:** Fleet Operations lead (role proposed) · Fleet Operations

**Risk statement (from the risk register):** The absence of documented backup restoration testing for the Fleet Operations Platform could result in incomplete or unsuccessful data recovery following a system failure or disruptive event. This could lead to permanent data loss, prolonged operational downtime, delayed recovery, financial loss, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Backups. Fleet Operations Platform has weekly snapshots with no recorded restore test. Customer portal is backed up daily and restoration is tested quarterly.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: AWS Backup restore testing plan/job status where supported and cost-approved; data usability and recovery decisions require verification.

**References:** [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) · [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

