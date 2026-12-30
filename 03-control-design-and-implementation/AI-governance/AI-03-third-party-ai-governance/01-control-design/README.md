# AI-03 | Third-party AI governance

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | NIST AI RMF 1.0 GOVERN 6.1 |
| **Control type** | Preventive |
| **Proposed technology/process** | Supplier AI due diligence checklist, contract clauses and approval register |
| **Control objective** | Establish AI-specific supplier policies and procedures, including risk-based contractual and assurance requirements. |
| **Proposed control requirements** | Husky Engines shall require risk-based AI supplier due diligence and approved contractual obligations covering intended use, model/data provenance, testing, change notification, incident reporting, access to relevant assurance and corrective actions. Safety-critical supplier exceptions require documented Safety and risk-owner review before acceptance. |
| **Proposed control owner** | Procurement lead; Safety and AI governance reviewers |
| **Scope** | AI-enabled suppliers and provider contracts impacting safety or training data |
| **Frequency** | Before onboarding/renewal/material change; annual high-risk review |
| **Expected evidence** | AI supplier questionnaire, assurance review, contract clauses, approval and exception log |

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

**Automation boundary:** Manual; automate evidence request/expiry tracking, not contract or safety assurance judgment.

**References:** [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

