# AI-09 | AI safety evaluation

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MEASURE 2.6 |
| **Control type** | Preventive/detective |
| **Proposed technology/process** | Approved safety evaluation plan, representative simulation/test harness, evidence register |
| **Control objective** | Regularly evaluate AI safety risks, validate safe operation and failure behavior against risk tolerance, and document safety metrics and results. |
| **Proposed control requirements** | Husky Engines shall evaluate safety-relevant AI systems and supplier components against documented operating conditions, hazards, approved tolerances and safe failure criteria before deployment and after material changes. Safety reviewers shall document test results and limitations and shall not authorize deployment when unacceptable safety risks remain unresolved. |
| **Proposed control owner** | Head of Safety; independent validation team |
| **Scope** | Safety-relevant internal AI and supplier components; relevant operating conditions |
| **Frequency** | Before deployment/material change; recurring annual review |
| **Expected evidence** | Safety test plan, traceable scenarios/results, hazard log, reviewer approval and retest |

## Associated risks

### RC-08: Inadequate third-party AI oversight

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Head of Safety (Priya Raman) · Safety

**Risk statement (from the risk register):** Inadequate oversight of third-party AI systems and supplier AI practices may result in the integration of AI-enabled components or training data with unidentified vulnerabilities, inadequate safeguards, or unreliable performance, potentially compromising vehicle safety and resulting in physical harm, financial losses, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 1, Marcus: supplier AI practices have not been examined. Part 3, Vendors and AI records: Merlion firmware uses ML for heat and sensor fusion; Hanbit uses AI vision inspection; LabelForge uses AI-assisted labeling. No vendor contract asks about AI.

### RC-10: Inadequate AI inventory and model governance

**Inherent risk:** **15/25 · High**  
**Registered risk owner:** AI Engineering lead (role proposed) · AI Engineering

**Risk statement (from the risk register):** The absence of a formal AI inventory and insufficient model governance oversight could result in unidentified AI assets, inadequate deployment traceability, unclear accountability, and undetected model vulnerabilities or performance degradation. These conditions could delay risk identification, incident response, and remediation, potentially resulting in unreliable AI outputs, operational disruptions, threats to human safety, financial loss, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: AI. No AI-system inventory; model releases use two-person engineering sign-off with no outside-engineering review. Training-data sources are tracked in engineering spreadsheets. Systems and owners: AI Engineering owns the model training pipeline.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Manual safety judgment; automate results ingestion/threshold checks only for validated test harness. No road tests or claims of product safety compliance.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

