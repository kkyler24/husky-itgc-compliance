# Husky Engines Control Mapping Register

[Control Mappings](./README.md) · [Risk Register](../01-risk-management/risk-register.md)

I selected 14 baseline IT general controls using [GAO/CIGIE FISCAM, June 2026](https://www.gao.gov/assets/gao-26-108633.pdf) and [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) as references. I also selected 11 AI governance safeguards informed by [NIST AI RMF 1.0 (NIST AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf). ITGC and AI IDs are specific to this project; AI RMF subcategories are voluntary risk management outcomes, not prescriptive controls. The objectives translate those outcomes into proposed Husky-specific safeguards.

One row per control or AI safeguard. Swipe or scroll right to see the objectives and risk links. One risk can map to multiple controls (one-to-many), and one control can map to multiple risks. RC-02's ITGC mapping is confirmed; other ITGC links are preliminary. The AI selections are approved and their risk links are documented below. Mapping does not establish implementation or effectiveness. Related AI safeguards can share policies, workflows and evidence; the separate entries preserve traceability to each selected RMF outcome.

| Control&nbsp;ID | Control&nbsp;name | Framework&nbsp;/&nbsp;source&nbsp;reference | Control&nbsp;objective | Risk&nbsp;mapping |
| --- | --- | --- | --- | --- |
| ITGC-01 | Multi-factor authentication | NIST IA-2(1), IA-2(2) | Require&nbsp;MFA&nbsp;for&nbsp;in-scope&nbsp;human&nbsp;sign-ins,&nbsp;including privileged and non-privileged accounts. | RC-01 |
| ITGC-02 | Periodic access reviews | FISCAM AC.02.03.08 | Review access against current job needs and remove or correct access that is no longer appropriate. | RC-01, RC-04 |
| ITGC-03 | Third-party vehicle physical access | FISCAM AC.04.01.06 | Restrict vehicle access to authorized FuelPoint personnel during refueling and related permitted activities. | RC-11 |
| ITGC-04 | Cryptographic data protection | FISCAM AC.03.02.01; NIST SC-28(1) | Protect designated data at rest with encryption. | RC-03 |
| ITGC-05 | Formal change authorization | FISCAM CM.02.01.01 | Ensure proposed changes are documented and authorized before implementation. | RC-04 |
| ITGC-06 | Secure configuration management | FISCAM CM.01.04.01 | Define and maintain approved secure settings for in-scope systems. | RC-03, RC-04 |
| ITGC-07 | System component inventory | FISCAM CM.01.02.01 | Maintain a current inventory of in-scope system components so they can be accounted for and managed. | RC-06 |
| ITGC-08 | Audit log generation | FISCAM AC.05.01.03 | Ensure required administrative and security-relevant activity is recorded across in-scope systems and regions. | [RC-02](#rc-02-incomplete-cloud-audit-logging) |
| ITGC-09 | Security log monitoring | FISCAM AC.05.02.01 | Ensure audit records are monitored to identify, escalate and investigate suspicious activity in a timely manner. | [RC-02](#rc-02-incomplete-cloud-audit-logging) |
| ITGC-10 | Vulnerability monitoring and scanning | FISCAM CM.03.01.01 | Identify vulnerabilities in in-scope systems through recurring monitoring and scanning. | RC-06 |
| ITGC-11 | Patch and vulnerability remediation | FISCAM CM.03.02.01 | Prioritize and remediate identified vulnerabilities based on risk. | RC-06 |
| ITGC-12 | Backup restoration testing | NIST CP-9(2) | Restore a sample of backed-up data to verify that it can be recovered. | RC-05 |
| ITGC-13 | Incident response preparedness | FISCAM SM.01.05.01, SM.01.05.02 | Maintain a current response plan, exercise it, and track corrective actions. | RC-07 |
| ITGC-14 | Risk-based third-party assurance | FISCAM SM.03.02.02; NIST SR-6 | Classify suppliers by risk and use that rating to guide due diligence and ongoing assurance. | RC-09, RC-11 |
| AI-01 | AI system inventory | NIST AI RMF 1.0 GOVERN 1.6 | Maintain a current inventory of in-scope AI systems, including accountable owners, deployed versions and locations, with monitoring resources aligned to risk. | RC-10 |
| AI-02 | Roles and accountability | NIST AI RMF 1.0 GOVERN 2.1 | Document and communicate AI risk management roles, responsibilities and lines of communication. | RC-10 |
| AI-03 | Third-party AI governance | NIST AI RMF 1.0 GOVERN 6.1 | Establish AI-specific supplier policies and procedures, including risk-based contractual and assurance requirements. | RC-08 |
| AI-04 | Third-party AI contingency planning | NIST AI RMF 1.0 GOVERN 6.2 | Establish contingency processes for failures or incidents involving high-risk third-party data or AI systems. | RC-08 |
| AI-05 | AI supply chain risk identification | NIST AI RMF 1.0 MAP 4.1 | Identify and document technology, legal and intellectual property risks associated with AI components, including third-party software and data. | RC-08 |
| AI-06 | AI component control identification | NIST AI RMF 1.0 MAP 4.2 | Identify and document internal safeguards addressing risks in AI components, including third-party technologies. | RC-08 |
| AI-07 | Independent AI assessment | NIST AI RMF 1.0 MEASURE 1.3 | Involve qualified personnel outside frontline model development or independent assessors in recurring AI assessments and updates. | RC-10 |
| AI-08 | Production AI monitoring | NIST AI RMF 1.0 MEASURE 2.4 | Monitor the behavior and functionality of deployed AI systems and their components. | RC-10 |
| AI-09 | AI safety evaluation | NIST AI RMF 1.0 MEASURE 2.6 | Regularly evaluate AI safety risks, validate safe operation and failure behavior against risk tolerance, and document safety metrics and results. | RC-08, RC-10 |
| AI-10 | Ongoing third-party AI monitoring | NIST AI RMF 1.0 MANAGE 3.1 | Regularly monitor risks and benefits of third-party AI resources and apply and document appropriate risk controls. | RC-08 |
| AI-11 | AI deployment decisions | NIST AI RMF 1.0 MANAGE 1.1 | Document whether AI systems meet intended objectives and whether development or deployment should proceed, informed by validation and risk assessment. | RC-10 |

## Mapping examples

RC-02 is confirmed. RC-01 and RC-04 remain preliminary examples; the AI examples document the selected safeguards and proposed Husky objectives. The table above includes all risk links recorded in the risk register. These diagrams show logical coverage, not evidence that the controls are effective.

### RC-02: Incomplete cloud audit logging

**Confirmed mapping · Inherent risk: 12/25 · High**

The main AWS account logs activity in only one of the four regions in use. Generating a record and monitoring it solve different problems: one makes activity visible, and the other gives the team a chance to act on it.

```mermaid
flowchart LR
    A["ITGC-08: Record activity"] --> R["RC-02: Incomplete cloud audit logging"]
    B["ITGC-09: Detect suspicious activity"] --> R
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fef3c7,stroke:#b45309,color:#451a03;
    class A,B control;
    class R risk;
```

| Control ID | Control objective |
| --- | --- |
| ITGC-08 | Ensure required administrative and security-relevant activity is recorded across in-scope systems and regions. |
| ITGC-09 | Ensure audit records are monitored to identify, escalate and investigate suspicious activity in a timely manner. |

### RC-01: Inconsistent MFA enforcement

**Proposed mapping for review · Inherent risk: 20/25 · Critical**

The Fleet Operations Platform and source code repository rely on passwords alone. MFA protects sign-ins, while access reviews can reduce exposure from accounts that should no longer have access. A review is not evidence that MFA is enforced.

```mermaid
flowchart LR
    A["ITGC-01: Protect sign-ins"] --> R["RC-01: Inconsistent MFA enforcement"]
    B["ITGC-02: Review who has access"] --> R
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fee2e2,stroke:#b91c1c,color:#450a0a;
    class A,B control;
    class R risk;
```

| Control ID | Control objective |
| --- | --- |
| ITGC-01 | Require MFA for in-scope human sign-ins, including privileged and non-privileged accounts. |
| ITGC-02 | Review access against current job needs and remove or correct access that is no longer appropriate. |

### RC-04: Inadequate infrastructure and software change management

**Proposed mapping for review · Inherent risk: 20/25 · Critical**

The case describes direct infrastructure changes with no approval record. Change authorization answers who approved a change; configuration management defines what settings should be maintained. Neither replaces the other.

```mermaid
flowchart LR
    A["ITGC-05: Authorize changes"] --> R["RC-04: Inadequate infrastructure and software change management"]
    B["ITGC-06: Maintain secure settings"] --> R
    C["ITGC-02: Review access"] --> R
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fee2e2,stroke:#b91c1c,color:#450a0a;
    class A,B,C control;
    class R risk;
```

| Control ID | Control objective |
| --- | --- |
| ITGC-05 | Ensure proposed changes are documented and authorized before implementation. |
| ITGC-06 | Define and maintain approved secure settings for in-scope systems. |
| ITGC-02 | Review access against current job needs and remove or correct access that is no longer appropriate. |

### RC-08: Inadequate third-party AI oversight

**One-to-many mapping · Inherent risk: 20/25 · Critical**

Supplier AI practices have not been examined and contracts do not address AI. Policy, component risk identification, safeguard identification, ongoing assurance, safety evaluation and contingency planning address different parts of supplier AI risk.

```mermaid
flowchart LR
    C0["AI-03: Govern supplier AI"] --> R["RC-08: Inadequate third-party AI oversight"]
    C1["AI-04: Plan for supplier failures"] --> R["RC-08: Inadequate third-party AI oversight"]
    C2["AI-05: Identify component risks"] --> R["RC-08: Inadequate third-party AI oversight"]
    C3["AI-06: Identify component safeguards"] --> R["RC-08: Inadequate third-party AI oversight"]
    C4["AI-09: Evaluate safety"] --> R["RC-08: Inadequate third-party AI oversight"]
    C5["AI-10: Monitor supplier risks"] --> R["RC-08: Inadequate third-party AI oversight"]
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fee2e2,stroke:#b91c1c,color:#450a0a;
    class C0,C1,C2,C3,C4,C5 control;
    class R risk;
```

| Control ID / AI RMF 1.0 | Control objective |
| --- | --- |
| AI-03 (GOVERN 6.1) | Establish AI-specific supplier policies and procedures, including risk-based contractual and assurance requirements. |
| AI-04 (GOVERN 6.2) | Establish contingency processes for failures or incidents involving high-risk third-party data or AI systems. |
| AI-05 (MAP 4.1) | Identify and document technology, legal and intellectual property risks associated with AI components, including third-party software and data. |
| AI-06 (MAP 4.2) | Identify and document internal safeguards addressing risks in AI components, including third-party technologies. |
| AI-09 (MEASURE 2.6) | Regularly evaluate AI safety risks, validate safe operation and failure behavior against risk tolerance, and document safety metrics and results. |
| AI-10 (MANAGE 3.1) | Regularly monitor risks and benefits of third-party AI resources and apply and document appropriate risk controls. |

### RC-10: Inadequate AI inventory and model governance

**One-to-many mapping · Inherent risk: 15/25 · High**

The case records no AI inventory, and model releases use two-person engineering sign-off without review outside engineering. Inventory, accountability, independent assessment, production monitoring, safety evaluation and deployment decisions provide complementary oversight. Existing engineering sign-off is not assumed absent.

```mermaid
flowchart LR
    C0["AI-01: Inventory systems"] --> R["RC-10: Inadequate AI inventory and model governance"]
    C1["AI-02: Assign accountability"] --> R["RC-10: Inadequate AI inventory and model governance"]
    C2["AI-07: Assess independently"] --> R["RC-10: Inadequate AI inventory and model governance"]
    C3["AI-08: Monitor production models"] --> R["RC-10: Inadequate AI inventory and model governance"]
    C4["AI-09: Evaluate safety"] --> R["RC-10: Inadequate AI inventory and model governance"]
    C5["AI-11: Authorize deployment decisions"] --> R["RC-10: Inadequate AI inventory and model governance"]
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fef3c7,stroke:#b45309,color:#451a03;
    class C0,C1,C2,C3,C4,C5 control;
    class R risk;
```

| Control ID / AI RMF 1.0 | Control objective |
| --- | --- |
| AI-01 (GOVERN 1.6) | Maintain a current inventory of in-scope AI systems, including accountable owners, deployed versions and locations, with monitoring resources aligned to risk. |
| AI-02 (GOVERN 2.1) | Document and communicate AI risk management roles, responsibilities and lines of communication. |
| AI-07 (MEASURE 1.3) | Involve qualified personnel outside frontline model development or independent assessors in recurring AI assessments and updates. |
| AI-08 (MEASURE 2.4) | Monitor the behavior and functionality of deployed AI systems and their components. |
| AI-09 (MEASURE 2.6) | Regularly evaluate AI safety risks, validate safe operation and failure behavior against risk tolerance, and document safety metrics and results. |
| AI-11 (MANAGE 1.1) | Document whether AI systems meet intended objectives and whether development or deployment should proceed, informed by validation and risk assessment. |

AI-09 is shared by RC-08 and RC-10: safety evaluation applies to safety-relevant supplier components and deployed Husky AI systems. GOVERN 6.2 is a proposed preventive safeguard; the case does not establish that supplier contingency processes are absent. The selected AI RMF outcomes do not alone establish automotive product-safety compliance.
