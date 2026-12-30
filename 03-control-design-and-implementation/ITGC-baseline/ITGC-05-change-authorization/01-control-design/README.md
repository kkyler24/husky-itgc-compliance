# ITGC-05 | Formal change authorization

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM CM.02.01.01 |
| **Control type** | Preventive |
| **Proposed technology/process** | Change ticket register; pull requests and protected release process; independent approval |
| **Control objective** | Ensure proposed changes are documented and authorized before implementation. |
| **Proposed control requirements** | Husky Engines shall require a recorded change request, impact assessment, test and rollback plan, and independent authorization before each production deployment. Safety-critical software and firmware releases shall require two authorized reviewers including Safety approval when safety is affected. Emergency changes shall follow a documented emergency authorization and retrospective review. |
| **Proposed control owner** | Change Management owner; Engineering approvers |
| **Scope** | Production infrastructure, software and firmware; safety-critical releases |
| **Frequency** | Each production change; emergency retrospective review within two business days |
| **Expected evidence** | Ticket, PR review/deployment timestamp, test artifacts, rollback and post-change validation |

## Associated risk

### RC-04: Inadequate infrastructure and software change management

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Vehicle Engineering lead (role proposed) · Vehicle Engineering

**Risk statement (from the risk register):** Inadequately reviewed infrastructure and software changes could result in infrastructure misconfigurations, unexpected software behavior, compatibility issues, system failures, or unauthorized access and disclosure of information. These events could lead to operational disruptions, loss of revenue, increased remediation costs, and reputational damage, as well as potential threats to human safety if a change affects a safety-critical vehicle system.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary and change records. 14 engineers change main AWS infrastructure directly; no approval record. Driving releases have two approvers; firmware 4.2.1 has one. Portal changes use tickets and peer review. Part 4, record 4: firmware test limited to documented perception regression.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: verify required PR approvals/status checks and match deployments to tickets; human evaluates testing adequacy and emergency rationale.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

