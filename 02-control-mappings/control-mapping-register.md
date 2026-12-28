# Husky Engines Control Mapping Register

[Control Mappings](./README.md) · [Risk Register](../01-risk-management/risk-register.md)

I selected 14 baseline IT general controls using [GAO/CIGIE FISCAM, June 2026](https://www.gao.gov/assets/gao-26-108633.pdf) and [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) as references. The ITGC IDs are specific to this project. The objectives describe what I want each control to accomplish at Husky.

One row per control. Swipe or scroll right to see the objectives and confirmed risk links.

| Control&nbsp;ID | Control&nbsp;name | Framework&nbsp;/&nbsp;source&nbsp;reference | Control&nbsp;objective | Confirmed&nbsp;risk&nbsp;mapping |
| --- | --- | --- | --- | --- |
| ITGC-01 | Multi-factor authentication | NIST IA-2(1), IA-2(2) | Require&nbsp;MFA&nbsp;for&nbsp;in-scope&nbsp;human&nbsp;sign-ins,&nbsp;including privileged and non-privileged accounts. |  |
| ITGC-02 | Periodic access reviews | FISCAM AC.02.03.08 | Review access against current job needs and remove or correct access that is no longer appropriate. |  |
| ITGC-03 | Third-party vehicle physical access | FISCAM AC.04.01.06 | Restrict vehicle access to authorized FuelPoint personnel during refueling and related permitted activities. |  |
| ITGC-04 | Cryptographic data protection | FISCAM AC.03.02.01; NIST SC-28(1) | Protect designated data at rest with encryption. |  |
| ITGC-05 | Formal change authorization | FISCAM CM.02.01.01 | Ensure proposed changes are documented and authorized before implementation. |  |
| ITGC-06 | Secure configuration management | FISCAM CM.01.04.01 | Define and maintain approved secure settings for in-scope systems. |  |
| ITGC-07 | System component inventory | FISCAM CM.01.02.01 | Maintain a current inventory of in-scope system components so they can be accounted for and managed. |  |
| ITGC-08 | Audit log generation | FISCAM AC.05.01.03 | Ensure required administrative and security-relevant activity is recorded across in-scope systems and regions. | [RC-02](#rc-02-incomplete-cloud-audit-logging) |
| ITGC-09 | Security log monitoring | FISCAM AC.05.02.01 | Ensure audit records are monitored to identify, escalate and investigate suspicious activity in a timely manner. | [RC-02](#rc-02-incomplete-cloud-audit-logging) |
| ITGC-10 | Vulnerability monitoring and scanning | FISCAM CM.03.01.01 | Identify vulnerabilities in in-scope systems through recurring monitoring and scanning. |  |
| ITGC-11 | Patch and vulnerability remediation | FISCAM CM.03.02.01 | Prioritize and remediate identified vulnerabilities based on risk. |  |
| ITGC-12 | Backup restoration testing | NIST CP-9(2) | Restore a sample of backed-up data to verify that it can be recovered. |  |
| ITGC-13 | Incident response preparedness | FISCAM SM.01.05.01, SM.01.05.02 | Maintain a current response plan, exercise it, and track corrective actions. |  |
| ITGC-14 | Risk-based third-party assurance | FISCAM SM.03.02.02; NIST SR-6 | Classify suppliers by risk and use that rating to guide due diligence and ongoing assurance. |  |

## Mapping examples

RC-02 is confirmed. RC-01 and RC-04 are examples of proposed mappings, not final coverage. The remaining risks are not mapped in this register yet. I’m reviewing specialized AI safeguards separately using [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework).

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
    classDef control fill:#e0f2fe,stroke:#0369a1,color:#0c2842;
    classDef risk fill:#fee2e2,stroke:#b91c1c,color:#450a0a;
    class A,B control;
    class R risk;
```

| Control ID | Control objective |
| --- | --- |
| ITGC-05 | Ensure proposed changes are documented and authorized before implementation. |
| ITGC-06 | Define and maintain approved secure settings for in-scope systems. |
