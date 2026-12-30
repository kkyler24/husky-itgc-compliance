# AI-05 | AI supply chain risk identification

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MAP 4.1 |
| **Control type** | Detective/preventive |
| **Proposed technology/process** | AI component inventory, supply-chain risk worksheet, provenance records |
| **Control objective** | Identify and document technology, legal and intellectual property risks associated with AI components, including third-party software and data. |
| **Proposed control requirements** | Husky Engines shall identify and document technology, data provenance, legal/IP, security and safety risks of each in-scope third-party AI component before integration. Assessments shall identify affected use cases, evidence limitations, risk owners and treatment decisions, and be refreshed after material change. |
| **Proposed control owner** | AI Engineering lead; Legal, Security and Safety review |
| **Scope** | Third-party model, firmware, training data and inspection AI components |
| **Frequency** | Before integration; on component/version/material change; annual reassessment |
| **Expected evidence** | Component inventory, provenance/rights evidence, risk worksheet, review and risk treatment records |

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

**Automation boundary:** Manual judgment; automate metadata completeness and version reconciliation.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

