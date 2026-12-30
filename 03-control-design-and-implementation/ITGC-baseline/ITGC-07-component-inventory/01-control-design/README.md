# ITGC-07 | System component inventory

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM CM.01.02.01 |
| **Control type** | Detective |
| **Proposed technology/process** | AWS Config resource inventory; service exports; asset register |
| **Control objective** | Maintain a current inventory of in-scope system components so they can be accounted for and managed. |
| **Proposed control requirements** | Husky Engines shall maintain a current inventory of in-scope system components, including unique identifier, account/region, owner, type, environment, criticality and scanning coverage. IT Asset Management shall reconcile the inventory monthly against authoritative discovery sources and resolve discrepancies within ten business days or document an approved exception. |
| **Proposed control owner** | IT Asset Management lead; Cloud Platform maintains inventory |
| **Scope** | AWS assets, workloads and components within vulnerability management scope |
| **Frequency** | At creation/change/disposal; monthly reconciliation |
| **Expected evidence** | Dated inventory, discovery exports, reconciliation, owner certification and discrepancy tickets |

## Associated risk

### RC-06: Inconsistent vulnerability scanning

**Inherent risk:** **16/25 · High**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Inconsistent vulnerability scanning across Husky's environments could result in security vulnerabilities remaining unidentified and unremediated, increasing the likelihood of exploitation by threat actors. Successful exploitation could result in unauthorized access, data breaches, ransomware incidents, and operational disruptions, potentially leading to financial loss, regulatory penalties where applicable, reputational damage, and diminished business value.

**Supporting case evidence:** Case Part 3, Records: Vulnerability scanning. The main AWS account is scanned only when engineering requests it; the portal is scanned monthly and reports are sent to the VA.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: inventory collection and field completeness/coverage checks; owners and criticality need human validation.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [AWS Config inventory](https://docs.aws.amazon.com/config/latest/developerguide/viewing-the-aws-config-dashboard.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

