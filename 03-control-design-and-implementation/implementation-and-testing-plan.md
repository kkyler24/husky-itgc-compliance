# Implementation and testing plan

## Relationship to the original walkthrough

The original **ITGC testing workbook: step-by-step walkthrough** uses a Linux VM (Multipass/Ubuntu), Lynis, ten independently numbered controls, Python and GitHub Actions. Husky uses its existing 11 risks, 14 ITGCs and 11 NIST AI RMF safeguards. The original workbook's controls and scan outputs are not evidence about Husky and are not copied as results.

| Original walkthrough | Husky adaptation |
| --- | --- |
| Ten-control workbook | 25 selected safeguards, with individual design, procedure and test plans and a shared [test register](../05-audit-and-reporting/control-test-register.csv). |
| Linux VM and Lynis scan | Isolated AWS lab for selected cloud controls; manual procedures, scoped records and explicitly labeled simulations for non-lab controls. |
| Password aging and local syslog | Not Husky's selected control requirements. MFA, cloud logging and storage encryption are proposed demonstrations; no password-expiry requirement is introduced. |
| Raw evidence and Python result CSV | Obtain authoritative configuration/event data, preserve private originals, publish sanitized evidence and traceable results. |
| Report a failed control, fix and retest | Retain initial failure and new retest evidence; document condition, criteria, cause, impact, owner, remediation and status in the [findings register](../05-audit-and-reporting/findings-register.csv). |
| GitHub Actions on a new Ubuntu runner | Workflow runs checks against authorized AWS lab evidence using least-privilege temporary credentials or labeled fixtures. An Ubuntu runner is not itself the Husky AWS system. |
| Sample-size illustration | Define population, period, risk-based sample/coverage and rationale; no universal fixed sample sizes. One configuration change/test cannot demonstrate period-wide operation. |
| $0 local VM | AWS can incur charges. Review pricing, set budgets/alerts, use temporary resources, confirm teardown; budgets are not hard cost caps. |

New-access authorization and offboarding from the original workbook are useful foundational controls, but are outside the selected Husky scope except where access recertification detects inappropriate access. Any broader expansion requires a scope decision. NIST digital identity guidance discourages forced periodic password changes ([SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)); do not import the walkthrough's password maximum-age rule as a universal requirement.

## Automation scope

First build a small defensible AWS lab rather than claiming all 25 controls are fully automated. Candidate order: **ITGC-01 MFA** (first approved design), **ITGC-08 audit log generation**, and optionally **ITGC-04 storage encryption**. Broader automation candidates below are documented for later prioritization; no Terraform, Python, YAML, live findings or execution logs have been authored here.

| Control | Disposition | Potential automated component / limitation |
| --- | --- | --- |
| [ITGC-01](./ITGC-baseline/ITGC-01-MFA/01-control-design/README.md) | Priority lab candidate | PRIORITY LAB: automate CloudTrail event and coverage evaluation; root/IAM verification where APIs support; native Identity Center MFA settings separately inspected. Do not infer enforcement from device enrollment, a zero-event interval, or Terraform plan. |
| [ITGC-02](./ITGC-baseline/ITGC-02-access-reviews/01-control-design/README.md) | Future automation candidate | Candidate: collect entitlement lists and overdue review/removal indicators; human owner decides business need. |
| [ITGC-03](./ITGC-baseline/ITGC-03-physical-access/01-control-design/README.md) | Manual-led / supporting automation | Manual priority; automate expiry, transaction mismatch and access-log completeness only once actual equipment/vendor integration is verified. No real vehicle testing. |
| [ITGC-04](./ITGC-baseline/ITGC-04-cryptographic-protection/01-control-design/README.md) | Priority lab candidate | PRIORITY LAB candidate: check supported bucket configuration and object metadata independently; simulate legacy unencrypted status with explicitly labeled fixture, since new S3 uploads automatically encrypt. No claim of real unencrypted uploads. |
| [ITGC-05](./ITGC-baseline/ITGC-05-change-authorization/01-control-design/README.md) | Future automation candidate | Candidate: verify required PR approvals/status checks and match deployments to tickets; human evaluates testing adequacy and emergency rationale. |
| [ITGC-06](./ITGC-baseline/ITGC-06-secure-configuration/01-control-design/README.md) | Future automation candidate | Candidate: Terraform plan drift on managed resources and AWS Config rules; no drift claim for unmanaged assets or object-level settings. |
| [ITGC-07](./ITGC-baseline/ITGC-07-component-inventory/01-control-design/README.md) | Future automation candidate | Candidate: inventory collection and field completeness/coverage checks; owners and criticality need human validation. |
| [ITGC-08](./ITGC-baseline/ITGC-08-audit-log-generation/01-control-design/README.md) | Priority lab candidate | PRIORITY LAB: verify live trail coverage/status/selectors and sample delivery; Terraform drift only for managed trail settings. |
| [ITGC-09](./ITGC-baseline/ITGC-09-log-monitoring/01-control-design/README.md) | Future automation candidate | Candidate: automate alert/routing checks, detection evidence and overdue triage; people investigate and decide closure. |
| [ITGC-10](./ITGC-baseline/ITGC-10-vulnerability-scanning/01-control-design/README.md) | Future automation candidate | Candidate: automate coverage and finding export, stale/missing scan checks; not all AWS resources supported by Inspector. |
| [ITGC-11](./ITGC-baseline/ITGC-11-vulnerability-remediation/01-control-design/README.md) | Future automation candidate | Candidate: calculate due dates, aging and overdue counts; human confirms applicability, safety tradeoffs and remediation effectiveness. |
| [ITGC-12](./ITGC-baseline/ITGC-12-backup-restoration/01-control-design/README.md) | Future automation candidate | Candidate: AWS Backup restore testing plan/job status where supported and cost-approved; data usability and recovery decisions require verification. |
| [ITGC-13](./ITGC-baseline/ITGC-13-incident-response/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate document-review reminders and overdue action reporting, not preparedness judgment. |
| [ITGC-14](./ITGC-baseline/ITGC-14-third-party-assurance/01-control-design/README.md) | Manual-led / supporting automation | Manual decisions; automate risk-tier completeness, evidence-expiry and overdue review reminders. |
| [AI-01](./AI-governance/AI-01-system-inventory/01-control-design/README.md) | Future automation candidate | Candidate: validate required inventory fields and reconcile identifiers with deployment metadata; human validates intended use and tier. |
| [AI-02](./AI-governance/AI-02-roles-accountability/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate completeness and review-due reminders. |
| [AI-03](./AI-governance/AI-03-third-party-ai-governance/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate evidence request/expiry tracking, not contract or safety assurance judgment. |
| [AI-04](./AI-governance/AI-04-third-party-contingency/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate action tracking and dependency-review reminders. |
| [AI-05](./AI-governance/AI-05-supply-chain-risk/01-control-design/README.md) | Manual-led / supporting automation | Manual judgment; automate metadata completeness and version reconciliation. |
| [AI-06](./AI-governance/AI-06-component-controls/01-control-design/README.md) | Future automation candidate | Candidate: automate orphan-risk/missing evidence checks; human judges adequacy. |
| [AI-07](./AI-governance/AI-07-independent-assessment/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate missing signoff/date indicators, not independent assessment. |
| [AI-08](./AI-governance/AI-08-production-monitoring/01-control-design/README.md) | Future automation candidate | Candidate: automate coverage and threshold alerts from approved telemetry; no actual truck telemetry or ML performance assumed. |
| [AI-09](./AI-governance/AI-09-safety-evaluation/01-control-design/README.md) | Manual-led / supporting automation | Manual safety judgment; automate results ingestion/threshold checks only for validated test harness. No road tests or claims of product safety compliance. |
| [AI-10](./AI-governance/AI-10-third-party-monitoring/01-control-design/README.md) | Manual-led / supporting automation | Manual; automate evidence freshness, due dates and version-change prompts. |
| [AI-11](./AI-governance/AI-11-deployment-decisions/01-control-design/README.md) | Future automation candidate | Candidate: automate presence/timing/version of required approvals and release gating; human decides risk acceptability. |

## Evidence and GitHub Actions

Before each technical test, define the test ID, target scope, population, criteria, and expected behavior. Obtain evidence from the actual scoped AWS account, record the UTC collection time, account alias (sanitized), region, evidence source and queried period, and correlate results to the evidence. Distinguish real lab output from fixtures; avoid storing raw sensitive logs, secrets, state or personal identifiers in this public repository. Preserve private originals and retention controls separately.

Per run, place sanitized output in the individual control's testing evidence area or publish a downloadable GitHub Actions artifact; planned names:

- `run.log`: collection and execution messages, errors, test IDs and timestamps.
- `results.csv`: control and test IDs, scope, expected criterion, actual observation, PASS/FAIL/INCONCLUSIVE/EXCEPTION, evidence reference, run ID, timestamp and commit SHA.
- `evidence-manifest.csv`: source, sanitized filename, SHA-256, capture date and scope; a hash fingerprints a file but does not prove authenticity by itself.

In Actions, show an intelligible step summary and preserve artifacts even on failures. Required failed checks and inconclusive collection errors must not produce a misleading green result; distinguish an expected rejection in a negative test from a failed control. Use OIDC with a repository/branch- or protected environment-scoped read-only role for live checks; do not expose long-lived AWS credentials. Scheduled checks can support daily/weekly cadence, but each human review obligation still needs a reviewer record. Set retention and archive sanitized evidence deliberately; workflow artifacts expire. No workflow exists yet.

References: [GitHub workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) · [AWS OIDC with GitHub Actions](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final).

## Progress and next step

Design and procedure specifications are proposed, pending owner review. The current mapping register still labels most ITGC risk links preliminary; the designs use those exact existing links without changing the register or inventing additional mappings. All 25 control testing status entries remain NOT TESTED. No residual score is changed. Begin with local developer tools and a safe AWS lab, then implement the first selected control and collect fresh evidence. Manual implementation plans are ready for execution when responsible stakeholders and systems are available; document actual results rather than pre-filling evidence.
