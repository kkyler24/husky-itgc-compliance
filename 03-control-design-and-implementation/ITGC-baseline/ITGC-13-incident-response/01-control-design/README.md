# ITGC-13 | Incident response preparedness

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM SM.01.05.01, SM.01.05.02 |
| **Control type** | Corrective/preventive |
| **Proposed technology/process** | Version-controlled documentation, contact roster, incident exercise log |
| **Control objective** | Maintain a current response plan, exercise it, and track corrective actions. |
| **Proposed control requirements** | Husky Engines shall maintain a current incident response plan and related security procedures, including named roles, escalation, notification, containment, recovery and safety coordination. The plan shall be reviewed and exercised annually and after material changes; corrective actions shall have owners and deadlines and be tracked to closure. |
| **Proposed control owner** | Security Incident Response lead; relevant business and Safety leads |
| **Scope** | IR plan, policies, contacts, response exercise and actions |
| **Frequency** | Annual review and exercise; after significant incident/change; monthly actions review |
| **Expected evidence** | IRP version, contact verification, exercise agenda/transcript summary, after-action report, action log |

## Associated risk

### RC-07: Inadequate incident response preparedness and documentation management

**Inherent risk:** **12/25 · High**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Outdated incident response documentation, obsolete personnel assignments, inadequate policy lifecycle management, and insufficient response testing could result in unclear responsibilities, inconsistent security practices, delayed incident escalation, ineffective containment, and prolonged recovery. These weaknesses could exacerbate security incidents, resulting in operational disruption, regulatory noncompliance where applicable, financial loss, reputational damage, and potential threats to human safety.

**Supporting case evidence:** Case Part 3, Records: Incident Response Plan (Feb 2022) names a lead who left in 2024; no exercise recorded. Portal plan tested annually. Existing policies: security/compliance documents dated 2020–2023; vendor policy draft. Part 2: compliance lead asserts annual reviews.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Supporting: review-due reminders and overdue document/exercise/action tracking; plan maintenance, exercises and approval remain human-led.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

Automate checks of documented next review dates, upcoming reminders (30 days), missing review approvals, overdue exercise/corrective action deadlines, and output follow-up owners. Do not approve a policy, conduct an exercise, or infer preparedness from a reminder. [Synthetic date fixtures](../03-control-testing/fixtures/README.md).
