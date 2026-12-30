# AI-06 | AI component control identification

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MAP 4.2 |
| **Control type** | Preventive/detective |
| **Proposed technology/process** | Component-control matrix, validation records, requirements tracker |
| **Control objective** | Identify and document internal safeguards addressing risks in AI components, including third-party technologies. |
| **Proposed control requirements** | Husky Engines shall map each identified third-party and internal AI component risk to documented safeguards, including their purpose, responsible owner, validation criteria and evidence. Uncovered or unvalidated material risks shall be escalated before integration. |
| **Proposed control owner** | AI Engineering lead; Security and Safety |
| **Scope** | Risks identified for AI components and their integration points |
| **Frequency** | Before integration/release; after material change |
| **Expected evidence** | Component risk/control matrix, requirement and validation links, gap/decision log |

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

**Automation boundary:** Candidate: automate orphan-risk/missing evidence checks; human judges adequacy.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

