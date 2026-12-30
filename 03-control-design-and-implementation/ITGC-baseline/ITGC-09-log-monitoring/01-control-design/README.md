# ITGC-09 | Security log monitoring

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM AC.05.02.01 |
| **Control type** | Detective/corrective |
| **Proposed technology/process** | CloudTrail, CloudWatch Logs/EventBridge and alert routing; incident queue |
| **Control objective** | Ensure audit records are monitored to identify, escalate and investigate suspicious activity in a timely manner. |
| **Proposed control requirements** | Husky Engines shall monitor required security and administrative events using approved detection rules and alert routing. Security Operations shall review alerts and relevant event records daily, investigate potential unauthorized activity, and triage critical alerts within one hour of detection. Detection rules and routing shall be tested quarterly and after relevant changes. |
| **Proposed control owner** | Security Operations lead |
| **Scope** | Critical administrative events, MFA violations and log delivery failures in scoped AWS systems |
| **Frequency** | Continuous alert evaluation; daily review; critical alerts triaged within one hour |
| **Expected evidence** | Alert configuration, test event/notification, timestamped review and incident tickets |

## Associated risk

### RC-02: Incomplete cloud audit logging

**Inherent risk:** **12/25 · High**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Due to Audit logging being enabled in only 1 of the 4 regions in use for Husky’s main aws account, unauthorized or erroneous changes to the fleet operations platform and its data may occur without being detected or attributed resulting in delayed incident response, inability to reconstruct events, provide audit evidence, and reduction of accountability and ability to attribute administrative actions. This could affect Husky’s compliance with required regulation and contracts, in addition to prolonged operational disruption or increased recovery cost.

**Supporting case evidence:** Case Part 3, Records: Cloud account summary. Main AWS account audit logging is enabled in 1 of 4 regions in use; 14 engineers make infrastructure changes directly in the console. Customer portal logging covers every region in use.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Candidate: automate alert/routing checks, detection evidence and overdue triage; people investigate and decide closure.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [CloudTrail and CloudWatch](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cloudtrail-or-cloudwatch.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

