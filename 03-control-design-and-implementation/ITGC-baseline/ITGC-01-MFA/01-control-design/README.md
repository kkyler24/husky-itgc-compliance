# ITGC-01 | Multi-Factor Authentication

| Control attribute | Description |
| --- | --- |
| **References** | NIST SP 800-53 Rev. 5: IA-2(1), IA-2(2) |
| **Control type** | Preventive |
| **Proposed technology** | AWS IAM Identity Center |
| **Control objective** | Prevent unauthorized access resulting from compromised credentials by requiring MFA for all in-scope human user accounts. |
| **Proposed control requirements** | Husky Engines shall enforce multi-factor authentication (MFA) through AWS IAM Identity Center at every new sign-in for all in-scope privileged and non-privileged human users. Users without a registered MFA device shall complete enrollment at sign-in before access is granted. All in-scope human IAM users and AWS root users with active sign-in credentials shall have MFA enabled. Security Operations shall review AWS CloudTrail authentication events daily to identify and investigate potential MFA violations. MFA configurations shall be verified weekly and following relevant configuration changes to ensure continued compliance. |

## Current state vs. desired state

![Current MFA enforcement compared with the proposed sign-in flow: MFA enrollment at sign-in when needed, successful verification before access, and denied access when verification fails.](./mfa-current-vs-desired.png)

[Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Associated risk

### RC-01: Inconsistent MFA enforcement

**Inherent risk:** **20/25 · Critical**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Due to MFA not being enforced on the Fleet operation platform and the source code repository, this could result in an attacker gaining unauthorized access to critical systems and source code. This could potentially result in threat to human safety, financial loss and reputational damage.

**Supporting case evidence:** Case Part 3, Records: Identity report (November). 1,412 accounts; 861 enrolled in MFA. Email and customer portal require it; Fleet Operations Platform and source code repository use passwords only.

## Scope, roles and cadence

- **Scope:** In-scope workforce sign-in paths, AWS root and human IAM sign-ins; no workload identities.
- **Proposed control owner:** IAM lead (proposed); Security Operations reviews events.
- **Frequency:** Every new sign-in; daily event review; weekly and after relevant changes configuration checks.
- **Technology boundary:** Identity Center's native MFA settings are configured separately; Terraform manages only supported resources. Application federation and alternate sign-in routes require separate verification.
- **Expected evidence:** Identity Center settings, sign-in challenge/verification and completed sign-in events, scope inventory, daily review, weekly checks.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Primary: MFA configuration and authentication evidence checks; validate sign-in behavior separately. FuelPoint exception is scoped to its application, not an AWS MFA bypass.

**References:** [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) · [Always-on MFA](https://docs.aws.amazon.com/singlesignon/latest/userguide/mfa-getting-started.html) · [Device enrollment](https://docs.aws.amazon.com/singlesignon/latest/userguide/how-to-configure-mfa-device-enforcement.html) · [Sign-in events](https://docs.aws.amazon.com/singlesignon/latest/userguide/understanding-sign-in-events.html) · [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

FuelPoint tablet authentication has a separately scoped proposed application baseline extension and [EXC-001](../../../../04-exception-management/EXC-001-fuelpoint-tablet-mfa.md). It does not waive AWS IAM Identity Center, IAM/root, or customer portal MFA. No exception is active before approval.
