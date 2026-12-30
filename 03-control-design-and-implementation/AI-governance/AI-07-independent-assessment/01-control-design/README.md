# AI-07 | Independent AI assessment

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 MEASURE 1.3 |
| **Control type** | Detective |
| **Proposed technology/process** | Independent assessment checklist, reviewer competence/independence record, test report |
| **Control objective** | Involve qualified personnel outside frontline model development or independent assessors in recurring AI assessments and updates. |
| **Proposed control requirements** | Husky Engines shall require qualified reviewers independent of frontline model development to assess safety-relevant AI systems prior to material release and at least annually. Assessment shall cover intended use, known limitations, risk, validation evidence and unresolved findings, with documented conclusions and escalation. |
| **Proposed control owner** | Head of Safety; qualified reviewers independent of frontline development |
| **Scope** | Safety-relevant model releases and recurring AI assessments |
| **Frequency** | Prior to material release; annual recurring review |
| **Expected evidence** | Reviewer record, assessment report, findings and signoff |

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

**Automation boundary:** Manual; automate missing signoff/date indicators, not independent assessment.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

