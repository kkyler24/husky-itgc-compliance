# ITGC-01 | Multi-Factor Authentication

| Control attribute | Description |
| --- | --- |
| **References** | NIST SP 800-53 Rev. 5: IA-2(1), IA-2(2) |
| **Control type** | Preventive |
| **Proposed technology** | AWS IAM Identity Center |
| **Control objective** | Prevent unauthorized access resulting from compromised credentials by requiring MFA for all in-scope human user accounts. |
| **Proposed control requirements** | Husky Engines shall enforce MFA for all in-scope privileged and non-privileged human user accounts at every new sign-in. Access to protected systems shall only be granted once MFA is enabled and successfully verified. Users without MFA enabled shall be redirected to set it up at sign-in. |

## Current state vs. desired state

![Current MFA enforcement compared with the proposed sign-in flow: MFA enrollment at sign-in when needed, successful verification before access, and denied access when verification fails.](./mfa-current-vs-desired.png)

[Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)
