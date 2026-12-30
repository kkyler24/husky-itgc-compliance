# AI-10 | Ongoing third-party AI monitoring

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MANAGE 3.1 |
| **Control type** | Detective/corrective |
| **Proposed technology/process** | Supplier assurance calendar, change/incident register, review checklist |
| **Control objective** | Regularly monitor risks and benefits of third-party AI resources and apply and document appropriate risk controls. |
| **Proposed control requirements** | Husky Engines shall monitor high-risk third-party AI resources quarterly and on material change or incident, including supplier version changes, performance, security risks, incidents, evidence freshness and realized benefits. Findings shall be assigned, escalated based on risk and tracked to closure. |
| **Proposed control owner** | Procurement lead; AI Engineering and Safety |
| **Scope** | In-scope third-party AI/data providers |
| **Frequency** | Quarterly high-risk review; on material change/incident; annual reassessment |
| **Expected evidence** | Supplier review reports, change notifications, assurance evidence, issue log and closure |

## Associated risk

### RC-08: Inadequate third-party AI oversight

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Head of Safety (Priya Raman) · Safety

**Risk statement (from the risk register):** Inadequate oversight of third-party AI systems and supplier AI practices may result in the integration of AI-enabled components or training data with unidentified vulnerabilities, inadequate safeguards, or unreliable performance, potentially compromising vehicle safety and resulting in physical harm, financial losses, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 1, Marcus: supplier AI practices have not been examined. Part 3, Vendors and AI records: Merlion firmware uses ML for heat and sensor fusion; Hanbit uses AI vision inspection; LabelForge uses AI-assisted labeling. No vendor contract asks about AI.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Manual; automate evidence freshness, due dates and version-change prompts.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

