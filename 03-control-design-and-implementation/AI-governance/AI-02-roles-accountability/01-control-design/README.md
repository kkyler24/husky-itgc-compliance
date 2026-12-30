# AI-02 | Roles and accountability

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 GOVERN 2.1 |
| **Control type** | Preventive |
| **Proposed technology/process** | RACI matrix, governance charter, escalation contacts |
| **Control objective** | Document and communicate AI risk management roles, responsibilities and lines of communication. |
| **Proposed control requirements** | Husky Engines shall document and communicate accountable AI risk management roles, decision authority, independent review, escalation and contact paths for each in-scope AI lifecycle activity. Roles shall be reviewed annually and following personnel or organizational changes. |
| **Proposed control owner** | Head of AI Engineering; Safety and GRC oversight |
| **Scope** | AI development, deployment, procurement, monitoring, incident and retirement decisions |
| **Frequency** | At onboarding/change; annual review |
| **Expected evidence** | Governance charter, RACI, role acknowledgments, review and decision records |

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

**Automation boundary:** Manual; automate completeness and review-due reminders.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

