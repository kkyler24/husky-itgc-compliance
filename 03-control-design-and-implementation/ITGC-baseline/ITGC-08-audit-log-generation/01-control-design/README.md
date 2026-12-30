# ITGC-08 | Audit log generation

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM AC.05.01.03 |
| **Control type** | Detective (enabling) |
| **Proposed technology/process** | AWS CloudTrail multi-Region trail, restricted S3 log destination, log validation |
| **Control objective** | Ensure required administrative and security-relevant activity is recorded across in-scope systems and regions. |
| **Proposed control requirements** | Husky Engines shall enable and maintain AWS CloudTrail coverage for management read/write events across all in-scope enabled regions and accounts, including required global service events. Required data events shall be defined according to risk. Logs shall be delivered to a protected destination with validation enabled and retention approved by Security; delivery and coverage shall be verified daily and following changes. |
| **Proposed control owner** | Cloud Platform lead; Security approves scope |
| **Scope** | All main and customer portal AWS accounts/regions; required administrative and security-relevant events |
| **Frequency** | Continuous; daily delivery/status review; after changes |
| **Expected evidence** | Trail settings, region/account inventory, status, event selectors, sanitized sample events and daily review record |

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

**Automation boundary:** Supporting: native CloudTrail collection and evidence export for MFA and logging; manually verify required coverage, selectors, delivery and retention. No separate infrastructure automation build.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [CloudTrail trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trails.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

Native CloudTrail event history is enabled by default for 90 days of management events per region/account; it does not prove full coverage, data events, or long-term retention. Inspect configured trails and delivery against requirements; use read-only evidence collection for the selected controls. No standalone Terraform CloudTrail automation build. [AWS documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html).
