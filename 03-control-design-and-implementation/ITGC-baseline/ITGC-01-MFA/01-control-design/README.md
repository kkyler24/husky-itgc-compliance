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
