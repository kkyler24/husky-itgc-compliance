# ITGC-06 | Secure configuration management

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM CM.01.04.01 |
| **Control type** | Preventive/detective/corrective |
| **Proposed technology/process** | Approved baseline, Terraform, AWS Config for supported resources |
| **Control objective** | Define and maintain approved secure settings for in-scope systems. |
| **Proposed control requirements** | Husky Engines shall maintain version-controlled, security-approved configuration baselines for in-scope infrastructure. Changes shall follow ITGC-05; unauthorized deviations shall be identified weekly and following relevant changes, triaged within one business day and remediated or formally excepted under an approved risk-based deadline. |
| **Proposed control owner** | Cloud Platform lead; Security approves baseline |
| **Scope** | In-scope AWS infrastructure, including storage and network configuration |
| **Frequency** | At provisioning/change; weekly drift checks; annual baseline review |
| **Expected evidence** | Baseline version/approval, inventory, plan or Config results, ticket, retest |

## Associated risks

### RC-03: Inadequate storage encryption

**Inherent risk:** **12/25 · High**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Unencrypted objects remain in 9 of Husky's 31 S3 buckets, with no documented evidence of an encryption review, which could lead to unauthorized disclosure of company data and loss of confidentiality. This could lead to financial loss, legal liability, reputational damage and potential loss of competitive advantage and diminished business value.

**Supporting case evidence:** Case Part 3, cloud account summary (Exhibit B): Nine of 31 S3 buckets in the main account contain unencrypted objects uploaded before January 5, 2023. Husky’s records contain no evidence that the encryption status of those older objects has been reviewed. Automatic encryption of new uploads does not establish the status of older data.

### RC-04: Inadequate infrastructure and software change management

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Vehicle Engineering lead (role proposed) · Vehicle Engineering

**Risk statement (from the risk register):** Inadequately reviewed infrastructure and software changes could result in infrastructure misconfigurations, unexpected software behavior, compatibility issues, system failures, or unauthorized access and disclosure of information. These events could lead to operational disruptions, loss of revenue, increased remediation costs, and reputational damage, as well as potential threats to human safety if a change affects a safety-critical vehicle system.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary and change records. 14 engineers change main AWS infrastructure directly; no approval record. Driving releases have two approvers; firmware 4.2.1 has one. Portal changes use tickets and peer review. Part 4, record 4: firmware test limited to documented perception regression.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: Terraform plan drift on managed resources and AWS Config rules; no drift claim for unmanaged assets or object-level settings.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [AWS Config dashboard and inventory](https://docs.aws.amazon.com/config/latest/developerguide/viewing-the-aws-config-dashboard.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

