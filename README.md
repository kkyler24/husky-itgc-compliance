# Husky Engines | ITGC Baseline Controls & Exception Management

A security exception is supposed to buy a team time to fix a problem. It shouldn't become a permanent workaround because nobody remembered when it expired. That's why I started this project.

I'm using my [Husky Engines case study](https://github.com/kkyler24/husky-engines-case-study), a fictional autonomous vehicle company, to show what happens after you find a control gap. The case gives me a concrete place to start: the company says it uses MFA everywhere, but the account records tell a different story. What happens when a vendor asks to use that same system without MFA? Who makes the call, what conditions come with the approval, and who follows up when it expires?

## The problem

Interim CEO Marcus Hale asks: How can we bring Husky Engines to a baseline level of compliance? That’s where I come in. I use the risks and evidence in the case to decide which IT general controls Husky needs, what those controls should look like in practice, and how to verify that they work.

## My role

I’m the GRC engineer on this solo project. I worked from the case evidence to write and score the risks, select controls, and document why they fit. The case provides the stakeholder perspectives; the assessment and design decisions are mine.

## How I approached it

I rated likelihood and business impact separately, then used the results to prioritize the risks. I drew on FISCAM and NIST SP 800-53 for the baseline ITGCs and used NIST AI RMF 1.0 separately for the AI risks.

I originally started with the exception workflow. The challenge was that an exception only makes sense when there’s a clear rule to make an exception to. So I put risk assessment and control mapping first and kept the vendor MFA scenario as the example I want to test once the rule is defined.

## What the work shows so far

The clearest example is **RC-02**: Husky’s main AWS account had audit logging in only one of four regions in use. I mapped that risk to two controls because generating logs gives the team a record of what happened, while monitoring gives someone a chance to notice and act on it. The mapping gives Husky’s operators a clear objective for each control and gives a reviewer something specific to verify. It doesn’t show the gaps have been fixed or that risk has gone down. That takes implementation and test evidence.

## Tools

I used GitHub and Markdown to document the assessment, risk register, and control mappings. Terraform and AWS are for the temporary lab; Python and GitHub Actions are for repeatable checks and evidence. Those are part of the build, not tools I’m claiming have already run here.

## What I took away

Picking a control is easier than explaining what evidence would convince someone it works. The logging example made that clear: a configuration can show that logs are collected, but it can’t show that anyone reviews them. Keeping those questions separate helps me write a better test later.

## Project Deliverables

I’m starting with the risks in the case, then using them to choose and design controls. The project has **11 identified risks**, **14 selected baseline IT general controls (ITGCs)** and **11 AI governance safeguards**. A control can address more than one risk, and a risk may need more than one control.

1. [Risk assessment](./01-risk-management/risk-assessment.md) and [risk register](./01-risk-management/risk-register.md)
2. [Control mappings](./02-control-mappings/README.md)
3. [Control Design and Implementation](./03-control-design-and-implementation/README.md): Each control has its own workspace for design, technical implementation, testing and compliance automation. Technical demonstrations are limited to selected controls.
4. [Exception management](./04-exception-management/README.md)
5. [Audit and reporting](./05-audit-and-reporting/README.md)

The repository is organized around individual controls while the project follows the same eight-phase methodology: risk assessment, control mapping, control design, technical implementation, control testing, compliance automation, exception management, and audit and reporting.

## Where to start

Start with [RC-02 in the Risk Register](./01-risk-management/risk-register.md), then find **ITGC-08** and **ITGC-09** in the [Control Mapping Register](./02-control-mappings/control-mapping-register.md). That shows how I went from case evidence and a risk score to two control objectives. The [Risk Assessment](./01-risk-management/risk-assessment.md) explains how I scored the risks.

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
