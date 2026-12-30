# AI-01 | AI system inventory

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 GOVERN 1.6 |
| **Control type** | Detective/preventive |
| **Proposed technology/process** | Model/system inventory using version-controlled register or approved model registry |
| **Control objective** | Maintain a current inventory of in-scope AI systems, including accountable owners, deployed versions and locations, with monitoring resources aligned to risk. |
| **Proposed control requirements** | Husky Engines shall maintain a current AI system inventory recording intended use, owner, risk tier, model/component version, deployment location, dependencies, data sources, approval and monitoring status. New or changed in-scope systems shall be registered before deployment and reconciled monthly. |
| **Proposed control owner** | AI Engineering lead; GRC registry steward |
| **Scope** | Safety-relevant AI systems, deployed models, supplier AI components, training pipeline |
| **Frequency** | Before deployment/change; monthly reconciliation |
| **Expected evidence** | Registry, deployment export, reconciliation, approval and gap records |

## Associated risk

### RC-10: Inadequate AI inventory and model governance

**Inherent risk:** **15/25 · High**  
**Registered risk owner:** AI Engineering lead (role proposed) · AI Engineering

**Risk statement (from the risk register):** The absence of a formal AI inventory and insufficient model governance oversight could result in unidentified AI assets, inadequate deployment traceability, unclear accountability, and undetected model vulnerabilities or performance degradation. These conditions could delay risk identification, incident response, and remediation, potentially resulting in unreliable AI outputs, operational disruptions, threats to human safety, financial loss, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: AI. No AI-system inventory; model releases use two-person engineering sign-off with no outside-engineering review. Training-data sources are tracked in engineering spreadsheets. Systems and owners: AI Engineering owns the model training pipeline.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: validate required inventory fields and reconcile identifiers with deployment metadata; human validates intended use and tier.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

