# ITGC-04 | Cryptographic data protection

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM AC.03.02.01; NIST SC-28(1) |
| **Control type** | Preventive/detective |
| **Proposed technology/process** | S3 default encryption and S3 Inventory encryption metadata; S3 Batch Operations or approved copy/remediation process |
| **Control objective** | Protect designated data at rest with encryption. |
| **Proposed control requirements** | Husky Engines shall configure approved server-side encryption for all in-scope S3 storage, verify encryption status of existing objects and applicable versions, and remediate unencrypted objects through authorized change procedures. Security shall review object-level encryption evidence monthly and after relevant configuration changes; exceptions shall be documented and time-bound. |
| **Proposed control owner** | Cloud Platform lead; data owners approve key/treatment requirements |
| **Scope** | All in-scope S3 buckets and stored objects/versions containing designated data |
| **Frequency** | All writes; monthly object-level inventory review and after configuration changes |
| **Expected evidence** | Bucket settings, inventory metadata and completeness reconciliation, signed remediation record, post-remediation inventory |

## Associated risk

### RC-03: Inadequate storage encryption

**Inherent risk:** **12/25 · High**  
**Registered risk owner:** Security team lead (Tom Lindqvist) · IT and Security

**Risk statement (from the risk register):** Unencrypted objects remain in 9 of Husky's 31 S3 buckets, with no documented evidence of an encryption review, which could lead to unauthorized disclosure of company data and loss of confidentiality. This could lead to financial loss, legal liability, reputational damage and potential loss of competitive advantage and diminished business value.

**Supporting case evidence:** Case Part 3, cloud account summary (Exhibit B): Nine of 31 S3 buckets in the main account contain unencrypted objects uploaded before January 5, 2023. Husky’s records contain no evidence that the encryption status of those older objects has been reviewed. Automatic encryption of new uploads does not establish the status of older data.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Primary: verify bucket default settings and object/version encryption evidence independently. Use labeled legacy fixture for negative tests; no actual unencrypted new S3 upload.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633) · [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) · [S3 encryption FAQ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

Automate bucket default configuration plus independent object/version metadata checks; keep legacy unencrypted fixtures distinct from live S3. Retain evidence of failure, approved change, and retest. Missing object metadata is inconclusive. No exception counted as PASS.
