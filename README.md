# Husky Engines | Security Exceptions & Risk Register

A security exception is supposed to buy a team time to fix a problem. It shouldn't become a permanent workaround because nobody remembered when it expired. That's why I started this project.

I'm using my [Husky Engines case study](https://github.com/kkyler24/husky-engines-case-study), a fictional autonomous vehicle company, to show what happens after you find a control gap. The case gives me a concrete place to start: the company says it uses MFA everywhere, but the account records tell a different story. What happens when a vendor asks to use that same system without MFA? Who makes the call, what conditions come with the approval, and who follows up when it expires?

## Project Deliverables

I’m starting with the risks in the case, then using them to choose and design controls. The project has **11 identified risks** and **14 selected baseline IT general controls (ITGCs)**. A control can address more than one risk, and a risk may need more than one control.

1. [Risk Assessment](./01-risk-management/risk-assessment.md)
2. [Control mappings](./02-control-mappings/README.md)
3. [Control design](./03-control-design/README.md)
4. [Technical implementation](./04-technical-implementation/README.md)
5. [Control testing](./05-control-testing/README.md)
6. [Compliance automation](./06-compliance-automation/README.md)
7. [Exception management](./07-exception-management/README.md)
8. [Audit and reporting](./08-audit-and-reporting/README.md)

<details>
<summary>Original project notes</summary>

These notes capture the original exception workflow idea. The deliverables above follow the current build order.

## What I'm building

1. **Intake and approval.** A GitHub issue form for the business reason, the data involved, and the safeguards that would stay in place. A likelihood × impact rubric guides who can approve it and for how long.
2. **A risk register.** I’m bringing my IT general controls (ITGC) work into the same project. The register connects findings from access reviews, change approvals, and other control checks to an owner, a decision, and a follow-up date.
3. **Checks and evidence.** Python and GitHub Actions will flag incomplete records, mismatched scores, expired exceptions, and overdue policy reviews. I’m also planning an access control policy, an exception procedure, sample council minutes, and a management response to an audit finding.

## What I want to prove first

One vendor MFA exception, from request to approval to follow-up. I'll use fictional records to show a failing run when that exception expires, then a passing run after a documented decision resolves the finding. The run report will show what was checked and why it passed or failed.

</details>
