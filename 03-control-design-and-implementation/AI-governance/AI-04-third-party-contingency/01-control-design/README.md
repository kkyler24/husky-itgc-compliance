# AI-04 | Third-party AI contingency planning

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 GOVERN 6.2 |
| **Control type** | Corrective/preventive |
| **Proposed technology/process** | Dependency map, supplier contingency plan, offline tabletop |
| **Control objective** | Establish contingency processes for failures or incidents involving high-risk third-party data or AI systems. |
| **Proposed control requirements** | Husky Engines shall maintain documented and exercised contingency plans for failures, loss of supply, incidents or withdrawal affecting high-risk third-party AI/data dependencies. Plans shall identify triggers, decision authority, approved fallback or safe-stop strategies, recovery conditions and supplier notification. |
| **Proposed control owner** | Safety lead; Fleet/AI Engineering and Procurement |
| **Scope** | High-risk supplier models, data and components |
| **Frequency** | Before use; annual exercise and after material dependency change |
| **Expected evidence** | Dependency map, contingency plan, exercise records, corrective actions |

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

**Automation boundary:** Manual; automate action tracking and dependency-review reminders.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

