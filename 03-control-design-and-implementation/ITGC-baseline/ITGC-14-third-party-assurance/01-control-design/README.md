# ITGC-14 | Risk-based third-party assurance

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM SM.03.02.02; NIST SR-6 |
| **Control type** | Preventive/detective |
| **Proposed technology/process** | Vendor inventory, risk-tiering questionnaire, assurance and contract review register |
| **Control objective** | Classify suppliers by risk and use that rating to guide due diligence and ongoing assurance. |
| **Proposed control requirements** | Husky Engines shall assess supplier risk based on criticality, access, data processing, product safety and dependencies rather than contract value alone. High-risk suppliers shall undergo documented security and applicable product-safety due diligence before onboarding and annually, with contractual requirements, findings, corrective actions and exception approvals tracked. |
| **Proposed control owner** | Procurement lead; Security and Safety assess |
| **Scope** | Suppliers including FuelPoint and product-critical suppliers; AI-specific paths AI-03 to AI-10 |
| **Frequency** | Before approval/renewal; annual high-risk review; on material change |
| **Expected evidence** | Tier register, due diligence, evidence review memo, contractual terms, findings and approval |

## Associated risks

### RC-09: Inadequate risk-based vendor assessments

**Inherent risk:** **15/25 · High**  
**Registered risk owner:** Procurement representative (Mei-Lin Zhao) · Procurement

**Risk statement (from the risk register):** Reliance on contract value rather than vendor risk exposure and business criticality to determine the level of third-party due diligence could result in the engagement of suppliers with inadequate security practices, insufficient regulatory compliance, or unvalidated product safety capabilities. This could expose Husky to supply chain compromises, unauthorized data disclosure, operational disruptions, and product safety failures, potentially resulting in financial loss, legal liability, physical harm, and reputational damage.

**Supporting case evidence:** Case Part 2, Mei-Lin: smaller contracts do not need full review. Part 3, Vendors: suppliers provide compute units, chassis, maps and labeled data. Vendor Management Policy remains a 2020 draft. Part 4, records 5 and 8: Merlion internal lot qualification; root-cause reports at its discretion.

### RC-11: Inadequate third-party vehicle access management

**Inherent risk:** **15/25 · High**  
**Registered risk owner:** Fleet Operations lead (role proposed) · Fleet Operations

**Risk statement (from the risk register):** Inadequate third-party physical access controls, static access credentials, insufficient access monitoring, and inadequate fuel card security could result in unauthorized vehicle access, component tampering, fraudulent transactions, or unauthorized vehicle release. These events could compromise vehicle integrity and operational safety, resulting in potential physical harm, financial loss, operational disruption, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, FuelPoint procedure v1 (2025) and agreement: install-set keypad code sent by onboarding email; attendants fuel, inspect and release trucks via tablet; fuel cards kept at register. Audit on 30 days’ notice. ASM-001–003 are simulation assumptions, not findings.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Manual decisions; automate risk-tier completeness, evidence-expiry and overdue review reminders.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

