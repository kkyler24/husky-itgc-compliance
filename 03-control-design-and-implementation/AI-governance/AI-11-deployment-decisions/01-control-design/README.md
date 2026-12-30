# AI-11 | AI deployment decisions

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MANAGE 1.1 |
| **Control type** | Preventive |
| **Proposed technology/process** | Release gate, decision record, validation/risk evidence register |
| **Control objective** | Document whether AI systems meet intended objectives and whether development or deployment should proceed, informed by validation and risk assessment. |
| **Proposed control requirements** | Husky Engines shall document go/no-go decisions for in-scope AI development and deployment based on intended objectives, validation evidence, independent assessment and residual risk against approved tolerance. Safety-critical releases shall require accountable Safety approval; unresolved unacceptable safety risk shall block release. |
| **Proposed control owner** | AI Governance decision authority; Safety and Engineering sign-off |
| **Scope** | Material AI development and deployment decisions |
| **Frequency** | Before material development or deployment decision; after material change |
| **Expected evidence** | Decision record, validation report, risk register, approval, deployment evidence and follow-up |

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

**Automation boundary:** Candidate: automate presence/timing/version of required approvals and release gating; human decides risk acceptability.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

