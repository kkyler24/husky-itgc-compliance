# Husky Engines Risk Register

[Assessment examples and scoring methodology](./README.md) · [Download the Excel register](./risk-register.xlsx)

This is the read-only view of the working Excel register. Scan the scores below, then open any record for its risk statement, evidence, and the reasoning behind its likelihood and impact ratings. All 11 inherent risk assessments have been reviewed. Risk categories and proposed risk owners are assigned for the project; treatment and residual assessment remain pending.

| ID | Risk | Likelihood | Impact | Inherent score | Review |
| --- | --- | ---: | ---: | ---: | --- |
| RC-01 | Inconsistent MFA enforcement | 4/5 | 5/5 | **20/25 · Critical** | Reviewed |
| RC-02 | Incomplete cloud audit logging | 3/5 | 4/5 | **12/25 · High** | Reviewed |
| RC-03 | Inadequate storage encryption | 3/5 | 4/5 | **12/25 · High** | Reviewed |
| RC-04 | Inadequate infrastructure and software change management | 4/5 | 5/5 | **20/25 · Critical** | Reviewed |
| RC-05 | Untested backup recovery | 3/5 | 4/5 | **12/25 · High** | Reviewed |
| RC-06 | Inconsistent vulnerability scanning | 4/5 | 4/5 | **16/25 · High** | Reviewed |
| RC-07 | Inadequate incident response preparedness and documentation management | 3/5 | 4/5 | **12/25 · High** | Reviewed |
| RC-08 | Inadequate third-party AI oversight | 4/5 | 5/5 | **20/25 · Critical** | Reviewed |
| RC-09 | Inadequate risk-based vendor assessments | 3/5 | 5/5 | **15/25 · High** | Reviewed |
| RC-10 | Inadequate AI inventory and model governance | 3/5 | 5/5 | **15/25 · High** | Reviewed |
| RC-11 | Inadequate third-party vehicle access management | 3/5 | 5/5 | **15/25 · High** | Reviewed |

## Risk records

Select a risk to expand it.

<details>
<summary><strong>RC-01: Inconsistent MFA enforcement</strong> · 20/25 (Critical)</summary>

**Risk category:** Cybersecurity / IAM

**Responsible department:** IT and Security

**Proposed risk owner:** Security team lead (Tom Lindqvist)

**Ownership basis:** IT and Security owns corporate identity and the source code repository; Fleet Operations owns the other affected platform. Coordinate with Fleet Operations.

**Risk statement:** Due to MFA not being enforced on the Fleet operation platform and the source code repository, this could result in an attacker gaining unauthorized access to critical systems and source code. This could potentially result in threat to human safety, financial loss and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Identity report (November). 1,412 accounts; 861 enrolled in MFA. Email and customer portal require it; Fleet Operations Platform and source code repository use passwords only.

**Likelihood justification:** Credential abuse is a documented initial-access concern in the 2026 Verizon Data Breach Investigations Report. The absence of enforced MFA on the Fleet Operations Platform and source code repository increases exposure to unauthorized access through compromised credentials. Industry breach data is not a probability estimate for Husky. Source: https://www.verizon.com/business/resources/T77a/reports/2026-dbir-data-breach-investigations-report.pdf#page=16

**Impact justification:** Unauthorized access to systems supporting autonomous vehicle operations could compromise sensitive data, intellectual property and safety-critical software, potentially resulting in severe physical harm, loss of life, operational disruption, financial and legal liability, and threats to organizational viability.

</details>

<details>
<summary><strong>RC-02: Incomplete cloud audit logging</strong> · 12/25 (High)</summary>

**Risk category:** Cybersecurity / Monitoring

**Responsible department:** IT and Security

**Proposed risk owner:** Security team lead (Tom Lindqvist)

**Ownership basis:** Tom leads the security team. The affected main AWS account supports Fleet Operations and AI Engineering workloads; coordinate with both teams.

**Risk statement:** Due to Audit logging being enabled in only 1 of the 4 regions in use for Husky’s main aws account, unauthorized or erroneous changes to the fleet operations platform and its data may occur without being detected or attributed resulting in delayed incident response, inability to reconstruct events, provide audit evidence, and reduction of accountability and ability to attribute administrative actions. This could affect Husky’s compliance with required regulation and contracts, in addition to prolonged operational disruption or increased recovery cost.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary. Main AWS account audit logging is enabled in 1 of 4 regions in use; 14 engineers make infrastructure changes directly in the console. Customer portal logging covers every region in use.

**Likelihood justification:** Incomplete audit logging does not directly provide an initial access vector but may enable unauthorized activity to remain undetected following the exploitation of other vulnerabilities. Additionally, direct infrastructure changes performed by 14 engineers create a reasonable possibility of erroneous or unauthorized changes occurring without adequate attribution. Limited logging coverage reduces Husky’s ability to investigate incidents, establish accountability and respond effectively.

**Impact justification:** Incomplete audit logging across the main AWS account could significantly impair incident detection, forensic investigation and recovery efforts. These deficiencies could result in prolonged operational disruption, significant financial losses, increased recovery costs and regulatory or contractual consequences where applicable.

</details>

<details>
<summary><strong>RC-03: Inadequate storage encryption</strong> · 12/25 (High)</summary>

**Risk category:** Cybersecurity / Data protection

**Responsible department:** IT and Security

**Proposed risk owner:** Security team lead (Tom Lindqvist)

**Ownership basis:** Assign security leadership accountability for the encryption baseline across main-account storage; Fleet Operations and AI Engineering own relevant workloads and data.

**Risk statement:** Unencrypted objects remain in 9 of Husky's 31 S3 buckets, with no documented evidence of an encryption review, which could lead to unauthorized disclosure of company data and loss of confidentiality. This could lead to financial loss, legal liability, reputational damage and potential loss of competitive advantage and diminished business value.

**Supporting case evidence:** Case Part 3, cloud account summary (Exhibit B): Nine of 31 S3 buckets in the main account contain unencrypted objects uploaded before January 5, 2023. Husky’s records contain no evidence that the encryption status of those older objects has been reviewed. Automatic encryption of new uploads does not establish the status of older data.

**Likelihood justification:** Possible (3). The agreed scenario establishes unencrypted objects, not public access or a compromised account. Unauthorized access to the affected stored data remains plausible but requires an additional exposure or access path; encryption alone would not prevent misuse of authorized access.

**Impact justification:** Major (4). Unauthorized disclosure of affected data could cause material financial loss, reputational damage and loss of competitive advantage if sensitive business data is involved. Exact object contents and access permissions are unknown; catastrophic safety impact is not established.

</details>

<details>
<summary><strong>RC-04: Inadequate infrastructure and software change management</strong> · 20/25 (Critical)</summary>

**Risk category:** Technology / Change management

**Responsible department:** Vehicle Engineering

**Proposed risk owner:** Vehicle Engineering lead (role proposed)

**Ownership basis:** Vehicle Engineering owns the vehicle compute unit and driving software. Coordinate infrastructure change management with IT and Security, Fleet Operations and AI Engineering; involve Safety for safety-critical changes.

**Risk statement:** Inadequately reviewed infrastructure and software changes could result in infrastructure misconfigurations, unexpected software behavior, compatibility issues, system failures, or unauthorized access and disclosure of information. These events could lead to operational disruptions, loss of revenue, increased remediation costs, and reputational damage, as well as potential threats to human safety if a change affects a safety-critical vehicle system.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary and change records. 14 engineers change main AWS infrastructure directly; no approval record. Driving releases have two approvers; firmware 4.2.1 has one. Portal changes use tickets and peer review. Part 4, record 4: firmware test limited to documented perception regression.

**Likelihood justification:** Likely (4). Direct infrastructure changes by 14 engineers without recorded approval create recurring opportunities for misconfiguration or erroneous changes. Firmware 4.2.1 had only one recorded approver. Driving software and portal review practices show the weakness is not universal.

**Impact justification:** Catastrophic (5). If inadequately reviewed changes affect safety-critical firmware or related vehicle systems, unexpected behavior could cause severe injury or loss of life.

</details>

<details>
<summary><strong>RC-05: Untested backup recovery</strong> · 12/25 (High)</summary>

**Risk category:** Operational / Resilience

**Responsible department:** Fleet Operations

**Proposed risk owner:** Fleet Operations lead (role proposed)

**Ownership basis:** Fleet Operations is the documented owner of the affected Fleet Operations Platform; the individual accountable lead is not named.

**Risk statement:** The absence of documented backup restoration testing for the Fleet Operations Platform could result in incomplete or unsuccessful data recovery following a system failure or disruptive event. This could lead to permanent data loss, prolonged operational downtime, delayed recovery, financial loss, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Backups. Fleet Operations Platform has weekly snapshots with no recorded restore test. Customer portal is backed up daily and restoration is tested quarterly.

**Likelihood justification:** Possible (3). System failure or another disruption could require restoration within the 12-month horizon. Weekly snapshots exist, but no recorded restore test demonstrates their recoverability. No failed restoration or backup failure is documented.

**Impact justification:** Major (4). Incomplete recovery could prolong loss of fleet visibility, disrupt operations and require costly reconstruction. Weekly snapshots may also leave recent data unrecoverable between snapshots. The case does not establish a specific RTO, RPO or actual amount of loss.

</details>

<details>
<summary><strong>RC-06: Inconsistent vulnerability scanning</strong> · 16/25 (High)</summary>

**Risk category:** Cybersecurity / Vulnerability management

**Responsible department:** IT and Security

**Proposed risk owner:** Security team lead (Tom Lindqvist)

**Ownership basis:** Tom leads security. Engineering requests scans in the main AWS account; coordinate coverage and remediation with the workload owners.

**Risk statement:** Inconsistent vulnerability scanning across Husky's environments could result in security vulnerabilities remaining unidentified and unremediated, increasing the likelihood of exploitation by threat actors. Successful exploitation could result in unauthorized access, data breaches, ransomware incidents, and operational disruptions, potentially leading to financial loss, regulatory penalties where applicable, reputational damage, and diminished business value.

**Supporting case evidence:** Case Part 3, Records: Vulnerability scanning. The main AWS account is scanned only when engineering requests it; the portal is scanned monthly and reports are sent to the VA.

**Likelihood justification:** Likely (4). An on-request scanning schedule creates recurring opportunities for vulnerabilities to remain undiscovered as systems and threats change. Exploitation is credible because detection may be delayed, but the case does not establish specific exploitable vulnerabilities or actual compromise.

**Impact justification:** Major (4). Successful exploitation could lead to unauthorized access, data disclosure, ransomware or prolonged disruption of cloud-supported operations, with material recovery costs and contractual or regulatory consequences where applicable. There is insufficient evidence to rate this general exposure catastrophic.

</details>

<details>
<summary><strong>RC-07: Inadequate incident response preparedness and documentation management</strong> · 12/25 (High)</summary>

**Risk category:** Operational / Incident preparedness

**Responsible department:** IT and Security

**Proposed risk owner:** Security team lead (Tom Lindqvist)

**Ownership basis:** Security leads incident response; Joanne Bright runs Compliance and owns policy maintenance coordination. Both are needed for the consolidated risk.

**Risk statement:** Outdated incident response documentation, obsolete personnel assignments, inadequate policy lifecycle management, and insufficient response testing could result in unclear responsibilities, inconsistent security practices, delayed incident escalation, ineffective containment, and prolonged recovery. These weaknesses could exacerbate security incidents, resulting in operational disruption, regulatory noncompliance where applicable, financial loss, reputational damage, and potential threats to human safety.

**Supporting case evidence:** Case Part 3, Records: Incident Response Plan (Feb 2022) names a lead who left in 2024; no exercise recorded. Portal plan tested annually. Existing policies: security/compliance documents dated 2020–2023; vendor policy draft. Part 2: compliance lead asserts annual reviews.

**Likelihood justification:** Possible (3). If a disruptive event occurs, obsolete personnel assignments and untested response arrangements create a credible risk of delayed escalation and uncoordinated action. Stale document dates alone do not establish that no policy reviews occurred; the annual-review assertion remains unverified.

**Impact justification:** Major (4). Delayed containment, notification and recovery could magnify disruption, financial loss and reputational harm. Safety impacts are possible during a vehicle-related incident, but the corporate IRP deficiency alone does not establish a direct catastrophic safety outcome.

</details>

<details>
<summary><strong>RC-08: Inadequate third-party AI oversight</strong> · 20/25 (Critical)</summary>

**Risk category:** Third-party / AI product safety

**Responsible department:** Safety

**Proposed risk owner:** Head of Safety (Priya Raman)

**Ownership basis:** Priya is the documented head of safety and can stop a driving release. Assign product-safety risk accountability to Safety, with Procurement, Vehicle Engineering and AI Engineering supporting supplier assurance.

**Risk statement:** Inadequate oversight of third-party AI systems and supplier AI practices may result in the integration of AI-enabled components or training data with unidentified vulnerabilities, inadequate safeguards, or unreliable performance, potentially compromising vehicle safety and resulting in physical harm, financial losses, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 1, Marcus: supplier AI practices have not been examined. Part 3, Vendors and AI records: Merlion firmware uses ML for heat and sensor fusion; Hanbit uses AI vision inspection; LabelForge uses AI-assisted labeling. No vendor contract asks about AI.

**Likelihood justification:** Likely (4). Husky's core business operations depend heavily on AI-enabled technologies provided by multiple critical suppliers. The absence of documented AI-specific supplier requirements and insufficient oversight of supplier AI practices create recurring opportunities for unidentified vulnerabilities, inadequate safeguards, unreliable performance or compromised training data to enter the product lifecycle. This extensive dependency and limited assurance support a likelihood rating of four, despite the absence of confirmed supplier AI failures.

**Impact justification:** Catastrophic (5). Unidentified reliability or safety weaknesses in firmware, inspected components or training data could affect autonomous vehicle behavior and lead to severe physical harm or loss of life. This is a conditional product-safety consequence, not a confirmed defect or crash.

</details>

<details>
<summary><strong>RC-09: Inadequate risk-based vendor assessments</strong> · 15/25 (High)</summary>

**Risk category:** Third-party / Vendor management

**Responsible department:** Procurement

**Proposed risk owner:** Procurement representative (Mei-Lin Zhao)

**Ownership basis:** Mei-Lin signs most vendor contracts and describes the contract-value review practice; coordinate risk-tiering with Security and Safety. Her formal job title is not provided.

**Risk statement:** Reliance on contract value rather than vendor risk exposure and business criticality to determine the level of third-party due diligence could result in the engagement of suppliers with inadequate security practices, insufficient regulatory compliance, or unvalidated product safety capabilities. This could expose Husky to supply chain compromises, unauthorized data disclosure, operational disruptions, and product safety failures, potentially resulting in financial loss, legal liability, physical harm, and reputational damage.

**Supporting case evidence:** Case Part 2, Mei-Lin: smaller contracts do not need full review. Part 3, Vendors: suppliers provide compute units, chassis, maps and labeled data. Vendor Management Policy remains a 2020 draft. Part 4, records 5 and 8: Merlion internal lot qualification; root-cause reports at its discretion.

**Likelihood justification:** Possible (3). Using contract value to limit due diligence can leave low-cost but safety- or data-critical suppliers insufficiently assessed. Dependence on external qualification and discretionary root-cause information adds uncertainty. A failed assessment or supplier compromise is not demonstrated.

**Impact justification:** Catastrophic (5). A material supplier defect or compromise affecting vehicle components, maps or training inputs could contribute to a serious safety failure, as well as disclosure or operational disruption. The rating reflects potential severe injury or loss of life from critical supply chain dependencies, not the value of a contract.

</details>

<details>
<summary><strong>RC-10: Inadequate AI inventory and model governance</strong> · 15/25 (High)</summary>

**Risk category:** AI governance / Model risk

**Responsible department:** AI Engineering

**Proposed risk owner:** AI Engineering lead (role proposed)

**Ownership basis:** AI Engineering is the documented owner of the model training pipeline. Assign accountable model-governance ownership to its lead, with Safety involvement for vehicle models.

**Risk statement:** The absence of a formal AI inventory and insufficient model governance oversight could result in unidentified AI assets, inadequate deployment traceability, unclear accountability, and undetected model vulnerabilities or performance degradation. These conditions could delay risk identification, incident response, and remediation, potentially resulting in unreliable AI outputs, operational disruptions, threats to human safety, financial loss, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, Records: AI. No AI-system inventory; model releases use two-person engineering sign-off with no outside-engineering review. Training-data sources are tracked in engineering spreadsheets. Systems and owners: AI Engineering owns the model training pipeline.

**Likelihood justification:** Possible (3). Without an inventory, model ownership, deployments and versions may be difficult to trace, hindering monitoring and remediation. Engineering release sign-off and training-data tracking already exist, so the evidence does not support calling all model releases ungoverned or an adverse event likely.

**Impact justification:** Catastrophic (5). An unidentified deployment or poorly traced safety-relevant model could delay correction of a defect or degraded performance in an operational vehicle. If this leads to unsafe behavior, severe injury or loss of life is plausible. No such model failure is documented.

</details>

<details>
<summary><strong>RC-11: Inadequate third-party vehicle access management</strong> · 15/25 (High)</summary>

**Risk category:** Physical security / Third-party access

**Responsible department:** Fleet Operations

**Proposed risk owner:** Fleet Operations lead (role proposed)

**Ownership basis:** FuelPoint attendants refuel, inspect and release trucks. Fleet Operations is a proposed accountable business owner for operational vehicle access; Finance owns fuel cards, and Procurement supports contract oversight.

**Risk statement:** Inadequate third-party physical access controls, static access credentials, insufficient access monitoring, and inadequate fuel card security could result in unauthorized vehicle access, component tampering, fraudulent transactions, or unauthorized vehicle release. These events could compromise vehicle integrity and operational safety, resulting in potential physical harm, financial loss, operational disruption, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, FuelPoint procedure v1 (2025) and agreement: install-set keypad code sent by onboarding email; attendants fuel, inspect and release trucks via tablet; fuel cards kept at register. Audit on 30 days’ notice. ASM-001–003 are simulation assumptions, not findings.

**Likelihood justification:** Possible (3). Third-party attendants have routine physical access and tablet release authority. The install-set code and register-held cards warrant scrutiny. Static credentials, inconsistent individual logging and inadequate transaction restrictions are agreed simulation assumptions; actual misuse, access scope and rotation practices are unverified.

**Impact justification:** Catastrophic (5). Unauthorized interference with a safety-relevant vehicle component or improper vehicle release could expose the public to severe injury or loss of life. Fuel card misuse separately creates financial exposure. No demonstrated tampering or unrestricted access to vehicle systems is asserted.

</details>

[Back to Risk Management](./README.md)
