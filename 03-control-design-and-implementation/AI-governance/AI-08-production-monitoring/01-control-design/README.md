# AI-08 | Production AI monitoring

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MEASURE 2.4 |
| **Control type** | Detective/corrective |
| **Proposed technology/process** | Model telemetry and incident queue (existing vendor/platform not established) |
| **Control objective** | Monitor the behavior and functionality of deployed AI systems and their components. |
| **Proposed control requirements** | Husky Engines shall monitor deployed AI systems against model-specific approved performance, reliability and safety indicators and alert thresholds. AI Operations shall review alerts daily, escalate safety-related excursions immediately under approved procedures, and retain version-linked monitoring and investigation evidence. |
| **Proposed control owner** | AI Operations lead; Safety oversees thresholds |
| **Scope** | Deployed in-scope AI models and components |
| **Frequency** | Continuous where feasible; daily alert review; after deployment changes |
| **Expected evidence** | Versioned metric definitions, telemetry coverage, alert/investigation records, threshold approvals |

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

**Automation boundary:** Candidate: automate coverage and threshold alerts from approved telemetry; no actual truck telemetry or ML performance assumed.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

