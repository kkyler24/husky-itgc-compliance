# 1. Risk management

I’m using the Husky Engines case to assess 11 risks before deciding which IT general controls to build and test. I wanted the reasoning to be visible alongside the numbers: what the case shows, what it doesn’t, and why each scenario matters to the business.

- [Download the Excel risk register](./risk-register.xlsx). It keeps all 11 risk records together, along with the fields for ownership, treatment, and residual risk.
- [Read the original case study](https://github.com/kkyler24/husky-engines-case-study).

## How I scored the risks

I used a 12-month assessment horizon and a semi-quantitative 5×5 scale informed by [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final). I rated **likelihood** and **impact** independently, then multiplied them to get the **inherent risk score**. The scales and bands below are working criteria for this project, not NIST requirements or measured probabilities.

| Score | Likelihood | Impact |
| --- | --- | --- |
| 1 | Rare: exceptional circumstances would be needed | Negligible: minimal disruption or loss |
| 2 | Unlikely: plausible but not expected | Minor: limited disruption or loss, manageable locally |
| 3 | Possible: a credible threat and realistic opportunity | Moderate: material disruption requiring management intervention |
| 4 | Likely: significant exposure and conditions that make the event more likely | Major: significant disruption, financial loss, sensitive data compromise, or legal consequences |
| 5 | Almost certain: compelling evidence of high probability | Catastrophic: severe physical harm, loss of life, or a threat to organizational viability |

**Working score bands:** Low 1–4 · Moderate 5–11 · High 12–19 · Critical 20–25.

I distinguished case evidence from assumptions and did not give credit for safeguards the case doesn’t establish. Inherent scores are not residual scores. Control selection and treatment decisions are separate from this assessment. This is a baseline ITGC exercise, not a FedRAMP or automotive safety determination.

## Risk assessments

The detailed sections below reflect the six reviewed assessments. The workbook also retains the five other risk statements and their proposed ratings as working material.

| Risk | Likelihood | Impact | Inherent risk |
| --- | ---: | ---: | --- |
| RC-01: Inconsistent MFA enforcement | 4/5 | 5/5 | 20/25 (Critical) |
| RC-02: Incomplete cloud audit logging | 3/5 | 4/5 | 12/25 (High) |
| RC-03: Inadequate storage encryption | 3/5 | 4/5 | 12/25 (High) |
| RC-04: Inadequate infrastructure and software change management | 4/5 | 5/5 | 20/25 (Critical) |
| RC-05: Untested backup recovery | 3/5 | 4/5 | 12/25 (High) |
| RC-06: Inconsistent vulnerability scanning | 4/5 | 4/5 | 16/25 (High) |

### RC-01: Inconsistent MFA enforcement

**Risk statement:** Due to MFA not being enforced on the Fleet operation platform and the source code repository, this could result in an attacker gaining unauthorized access to critical systems and source code. This could potentially result in threat to human safety, financial loss and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Identity report (November). 1,412 accounts; 861 enrolled in MFA. Email and customer portal require it; Fleet Operations Platform and source code repository use passwords only.

**Likelihood: 4/5 · Impact: 5/5 · Inherent risk: 20/25 (Critical)**

**Likelihood justification:** Credential abuse is a documented initial-access concern in the 2026 Verizon Data Breach Investigations Report. The absence of enforced MFA on the Fleet Operations Platform and source code repository increases exposure to unauthorized access through compromised credentials. Industry breach data is not a probability estimate for Husky. [Verizon 2026 DBIR, p. 16](https://www.verizon.com/business/resources/T77a/reports/2026-dbir-data-breach-investigations-report.pdf#page=16).

**Impact justification:** Unauthorized access to systems supporting autonomous vehicle operations could compromise sensitive data, intellectual property and safety-critical software, potentially resulting in severe physical harm, loss of life, operational disruption, financial and legal liability, and threats to organizational viability.

**Risk scenario**

```mermaid
flowchart TD
    A["Control deficiency<br/>MFA not enforced on critical systems"] --> B["Threat event<br/>Compromised credentials may allow unauthorized access"]
    B --> C["Technical consequences<br/>Source code compromise, unauthorized changes,<br/>data disclosure or operational disruption"]
    C --> D["Potential enterprise consequences<br/>Human safety, financial or legal liability,<br/>lost partnerships or reputational damage"]
    classDef gap fill:#DCEEFF,stroke:#3476AD,color:#142B45,stroke-width:1.5px
    classDef event fill:#FFF1CF,stroke:#A97016,color:#422C0E,stroke-width:1.5px
    classDef effect fill:#EEE6FF,stroke:#7654B5,color:#32214F,stroke-width:1.5px
    classDef consequence fill:#FDE5E8,stroke:#AF4A60,color:#521E2B,stroke-width:1.5px
    class A gap
    class B event
    class C effect
    class D consequence
```

### RC-02: Incomplete cloud audit logging

**Risk statement:** Due to Audit logging being enabled in only 1 of the 4 regions in use for Husky’s main aws account, unauthorized or erroneous changes to the fleet operations platform and its data may occur without being detected or attributed resulting in delayed incident response, inability to reconstruct events, provide audit evidence, and reduction of accountability and ability to attribute administrative actions. This could affect Husky’s compliance with required regulation and contracts, in addition to prolonged operational disruption or increased recovery cost.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary. Main AWS account audit logging is enabled in 1 of 4 regions in use; 14 engineers make infrastructure changes directly in the console. Customer portal logging covers every region in use.

**Likelihood: 3/5 · Impact: 4/5 · Inherent risk: 12/25 (High)**

**Likelihood justification:** Incomplete audit logging does not directly provide an initial access vector but may enable unauthorized activity to remain undetected following the exploitation of other vulnerabilities. Additionally, direct infrastructure changes performed by 14 engineers create a reasonable possibility of erroneous or unauthorized changes occurring without adequate attribution. Limited logging coverage reduces Husky’s ability to investigate incidents, establish accountability and respond effectively.

**Impact justification:** Incomplete audit logging across the main AWS account could significantly impair incident detection, forensic investigation and recovery efforts. These deficiencies could result in prolonged operational disruption, significant financial losses, increased recovery costs and regulatory or contractual consequences where applicable.

Missing logs don’t give someone access. They can let activity go unnoticed (the enabler) and make it harder to figure out what happened and recover (the disabler).

### RC-03: Inadequate storage encryption

**Risk statement:** Unencrypted objects remain in 9 of Husky's 31 S3 buckets, with no documented evidence of an encryption review, which could lead to unauthorized disclosure of company data and loss of confidentiality. This could lead to financial loss, legal liability, reputational damage and potential loss of competitive advantage and diminished business value.

**Supporting case evidence:** Case Part 3, cloud account summary (Exhibit B): Nine of 31 S3 buckets in the main account contain unencrypted objects uploaded before January 5, 2023. Husky’s records contain no evidence that the encryption status of those older objects has been reviewed. Automatic encryption of new uploads does not establish the status of older data.

**Likelihood: 3/5 · Impact: 4/5 · Inherent risk: 12/25 (High)**

**Likelihood justification:** Possible (3). The agreed scenario establishes unencrypted objects, not public access or a compromised account. Unauthorized access to the affected stored data remains plausible but requires an additional exposure or access path; encryption alone would not prevent misuse of authorized access.

**Impact justification:** Major (4). Unauthorized disclosure of affected data could cause material financial loss, reputational damage and loss of competitive advantage if sensitive business data is involved. Exact object contents and access permissions are unknown; catastrophic safety impact is not established.

### RC-04: Inadequate infrastructure and software change management

**Risk statement:** Inadequately reviewed infrastructure and software changes could result in infrastructure misconfigurations, unexpected software behavior, compatibility issues, system failures, or unauthorized access and disclosure of information. These events could lead to operational disruptions, loss of revenue, increased remediation costs, and reputational damage, as well as potential threats to human safety if a change affects a safety-critical vehicle system.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary and change records. 14 engineers change main AWS infrastructure directly; no approval record. Driving releases have two approvers; firmware 4.2.1 has one. Portal changes use tickets and peer review. Part 4, record 4: firmware test limited to documented perception regression.

**Likelihood: 4/5 · Impact: 5/5 · Inherent risk: 20/25 (Critical)**

**Likelihood justification:** Likely (4). Direct infrastructure changes by 14 engineers without recorded approval create recurring opportunities for misconfiguration or erroneous changes. Firmware 4.2.1 had only one recorded approver. Driving software and portal review practices show the weakness is not universal.

**Impact justification:** Catastrophic (5). If inadequately reviewed changes affect safety-critical firmware or related vehicle systems, unexpected behavior could cause severe injury or loss of life.

**Risk scenario**

```mermaid
flowchart TD
    A["Inadequately reviewed firmware change"] --> B["Unexpected vehicle system behavior"]
    B --> C["Safety-critical system failure"]
    C --> D["Potential severe injury or loss of life"]
    classDef gap fill:#DCEEFF,stroke:#3476AD,color:#142B45,stroke-width:1.5px
    classDef event fill:#FFF1CF,stroke:#A97016,color:#422C0E,stroke-width:1.5px
    classDef effect fill:#EEE6FF,stroke:#7654B5,color:#32214F,stroke-width:1.5px
    classDef consequence fill:#FDE5E8,stroke:#AF4A60,color:#521E2B,stroke-width:1.5px
    class A gap
    class B event
    class C effect
    class D consequence
```

### RC-05: Untested backup recovery

**Risk statement:** The absence of documented backup restoration testing for the Fleet Operations Platform could result in incomplete or unsuccessful data recovery following a system failure or disruptive event. This could lead to permanent data loss, prolonged operational downtime, delayed recovery, financial loss, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Backups. Fleet Operations Platform has weekly snapshots with no recorded restore test. Customer portal is backed up daily and restoration is tested quarterly.

**Likelihood: 3/5 · Impact: 4/5 · Inherent risk: 12/25 (High)**

**Likelihood justification:** Possible (3). System failure or another disruption could require restoration within the 12-month horizon. Weekly snapshots exist, but no recorded restore test demonstrates their recoverability. No failed restoration or backup failure is documented.

**Impact justification:** Major (4). Incomplete recovery could prolong loss of fleet visibility, disrupt operations and require costly reconstruction. Weekly snapshots may also leave recent data unrecoverable between snapshots. The case does not establish a specific RTO, RPO or actual amount of loss.

The weekly snapshot schedule raises a separate question about how much data Husky can afford to lose (RPO), while restore testing addresses how long recovery could take (RTO). The case does not specify either target.

### RC-06: Inconsistent vulnerability scanning

**Risk statement:** Inconsistent vulnerability scanning across Husky's environments could result in security vulnerabilities remaining unidentified and unremediated, increasing the likelihood of exploitation by threat actors. Successful exploitation could result in unauthorized access, data breaches, ransomware incidents, and operational disruptions, potentially leading to financial loss, regulatory penalties where applicable, reputational damage, and diminished business value.

**Supporting case evidence:** Case Part 3, Records: Vulnerability scanning. The main AWS account is scanned only when engineering requests it; the portal is scanned monthly and reports are sent to the VA.

**Likelihood: 4/5 · Impact: 4/5 · Inherent risk: 16/25 (High)**

**Likelihood justification:** Likely (4). An on-request scanning schedule creates recurring opportunities for vulnerabilities to remain undiscovered as systems and threats change. Exploitation is credible because detection may be delayed, but the case does not establish specific exploitable vulnerabilities or actual compromise.

**Impact justification:** Major (4). Successful exploitation could lead to unauthorized access, data disclosure, ransomware or prolonged disruption of cloud-supported operations, with material recovery costs and contractual or regulatory consequences where applicable. There is insufficient evidence to rate this general exposure catastrophic.

## Additional risks recorded in the register

### RC-07: Inadequate incident response preparedness and documentation management

**Risk statement:** Outdated incident response documentation, obsolete personnel assignments, inadequate policy lifecycle management, and insufficient response testing could result in unclear responsibilities, inconsistent security practices, delayed incident escalation, ineffective containment, and prolonged recovery. These weaknesses could exacerbate security incidents, resulting in operational disruption, regulatory noncompliance where applicable, financial loss, reputational damage, and potential threats to human safety.

### RC-08: Inadequate third-party AI oversight

**Risk statement:** Inadequate oversight of third-party AI systems and supplier AI practices may result in the integration of AI-enabled components or training data with unidentified vulnerabilities, inadequate safeguards, or unreliable performance, potentially compromising vehicle safety and resulting in physical harm, financial losses, legal liability, and reputational damage.

### RC-09: Inadequate risk-based vendor assessments

**Risk statement:** Reliance on contract value rather than vendor risk exposure and business criticality to determine the level of third-party due diligence could result in the engagement of suppliers with inadequate security practices, insufficient regulatory compliance, or unvalidated product safety capabilities. This could expose Husky to supply chain compromises, unauthorized data disclosure, operational disruptions, and product safety failures, potentially resulting in financial loss, legal liability, physical harm, and reputational damage.

### RC-10: Inadequate AI inventory and model governance

**Risk statement:** The absence of a formal AI inventory and insufficient model governance oversight could result in unidentified AI assets, inadequate deployment traceability, unclear accountability, and undetected model vulnerabilities or performance degradation. These conditions could delay risk identification, incident response, and remediation, potentially resulting in unreliable AI outputs, operational disruptions, threats to human safety, financial loss, legal liability, and reputational damage.

### RC-11: Inadequate third-party vehicle access management

**Risk statement:** Inadequate third-party physical access controls, static access credentials, insufficient access monitoring, and inadequate fuel card security could result in unauthorized vehicle access, component tampering, fraudulent transactions, or unauthorized vehicle release. These events could compromise vehicle integrity and operational safety, resulting in potential physical harm, financial loss, operational disruption, legal liability, and reputational damage.

[Back to Project Deliverables](../README.md#project-deliverables)
