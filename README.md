# Husky Engines | Security Exceptions & Risk Register

A security exception is supposed to buy a team time to fix a problem. It shouldn't become a permanent workaround because nobody remembered when it expired. That's why I started this project.

I'm using my [Husky Engines case study](https://github.com/kkyler24/husky-engines-case-study), a fictional autonomous vehicle company, to show what happens after you find a control gap. The case gives me a concrete place to start: the company says it uses MFA everywhere, but the account records tell a different story. What happens when a vendor asks to use that same system without MFA? Who makes the call, what conditions come with the approval, and who follows up when it expires?

## Project roadmap

I’m starting with the risks in the case, then using them to choose and design controls. The project has **11 identified risks** and a target of **10 IT general controls (ITGCs)**. A control can address more than one risk, and a risk may need more than one control.

| Phase | Status | What this phase will produce |
| --- | --- | --- |
| [01. Risk management](./01-risk-management/README.md) | In progress | Preliminary risk register covering all 11 risks |
| [02. Control mappings](./02-control-mappings/README.md) | Planned | Framework and scope rationale |
| [03. Control design](./03-control-design/README.md) | Planned | Control specifications |
| [04. Technical implementation](./04-technical-implementation/README.md) | Planned | Terraform configurations for the selected controls |
| [05. Control testing](./05-control-testing/README.md) | Planned | Test plan and test cases |
| [06. Compliance automation](./06-compliance-automation/README.md) | Planned | Automation scripts and GitHub Actions workflows |
| [07. Exception management](./07-exception-management/README.md) | Planned | Exception procedure and review queue |
| [08. Audit and reporting](./08-audit-and-reporting/README.md) | Planned | Audit findings and remediation tracker |

The numbered folders are the roadmap for new work. Existing folders and files are still in place.

<details>
<summary>Original project notes</summary>

These notes capture the original exception workflow idea. The roadmap above reflects the current build order and planned deliverables.

## What I'm building

1. **Intake and approval.** A GitHub issue form for the business reason, the data involved, and the safeguards that would stay in place. A likelihood × impact rubric guides who can approve it and for how long.
2. **A risk register.** I’m bringing my IT general controls (ITGC) work into the same project. The register connects findings from access reviews, change approvals, and other control checks to an owner, a decision, and a follow-up date.
3. **Checks and evidence.** Python and GitHub Actions will flag incomplete records, mismatched scores, expired exceptions, and overdue policy reviews. I’m also planning an access control policy, an exception procedure, sample council minutes, and a management response to an audit finding.

## What I want to prove first

One vendor MFA exception, from request to approval to follow-up. I'll use fictional records to show a failing run when that exception expires, then a passing run after a documented decision resolves the finding. The run report will show what was checked and why it passed or failed.

</details>
