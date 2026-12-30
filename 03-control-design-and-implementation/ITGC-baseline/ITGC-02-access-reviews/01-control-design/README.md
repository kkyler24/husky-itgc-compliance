# ITGC-02 | Periodic access reviews

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM AC.02.03.08 |
| **Control type** | Detective/corrective |
| **Proposed technology/process** | IAM Identity Center assignments, IAM/account and application exports; access review register |
| **Control objective** | Review access against current job needs and remove or correct access that is no longer appropriate. |
| **Proposed control requirements** | Husky Engines shall have each system owner certify all in-scope user and privileged access quarterly against current responsibilities, including third-party and inactive access. Unjustified permissions shall be removed or corrected within five business days of review, or sooner for urgent access risks; approved deviations shall be tracked to expiry. |
| **Proposed control owner** | IAM lead; application/data owners certify |
| **Scope** | Fleet platform, source repository, AWS administrative access and portal; privileged and standard users |
| **Frequency** | Quarterly; reassess on role change or termination; high-risk removals promptly |
| **Expected evidence** | Dated entitlement export, HR/contract reconciliation, owner certification, removal ticket and post-change export |

## Associated risks

### RC-01: Inconsistent MFA enforcement

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Due to MFA not being enforced on the Fleet operation platform and the source code repository, this could result in an attacker gaining unauthorized access to critical systems and source code. This could potentially result in threat to human safety, financial loss and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Identity report (November). 1,412 accounts; 861 enrolled in MFA. Email and customer portal require it; Fleet Operations Platform and source code repository use passwords only.

### RC-04: Inadequate infrastructure and software change management

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Vehicle Engineering lead (role proposed) · Vehicle Engineering

**Risk statement (from the risk register):** Inadequately reviewed infrastructure and software changes could result in infrastructure misconfigurations, unexpected software behavior, compatibility issues, system failures, or unauthorized access and disclosure of information. These events could lead to operational disruptions, loss of revenue, increased remediation costs, and reputational damage, as well as potential threats to human safety if a change affects a safety-critical vehicle system.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary and change records. 14 engineers change main AWS infrastructure directly; no approval record. Driving releases have two approvers; firmware 4.2.1 has one. Portal changes use tickets and peer review. Part 4, record 4: firmware test limited to documented perception regression.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Primary: compare prior/current actual entitlements with independently approved entitlements and owner recertification; report changes, mismatches and overdue remediation. Human approval is mandatory.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

The primary automation uses labeled synthetic identity, approved entitlement, prior actual and current actual snapshots. Normalize identity, scope, permission and source (direct/group); resolve effective grants and compare current actual to approved baseline and prior actual. Flag unexpected, missing, newly granted, removed, terminated-user and stale approval records. Owner decisions and remediation sign-off remain human; missing evidence is inconclusive and no script grants or revokes access. See [fixtures](../03-control-testing/fixtures/README.md) from the design/implementation directory.
