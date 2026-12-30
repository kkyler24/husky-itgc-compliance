# Husky Engines | ITGC Baseline Controls & Exception Management

[Husky Engines](https://github.com/kkyler24/husky-engines-case-study) is an international autonomous vehicle company that develops self-driving technology, operates a driverless freight fleet across the United States, and supplies autonomous driving systems to commercial fleet customers in Europe.

Following the departure of founder Rhea Calloway, Marcus Hale steps into the role of interim CEO. While experienced in engineering and product development, Marcus now faces a broader set of challenges involving security, regulatory compliance, operational risk and third-party oversight.

This project focuses on answering one of his primary questions: **How can Husky Engines achieve a baseline level of compliance without disrupting business operations?**

Through risk assessment, control design, technical implementation and compliance automation, I aim to establish foundational IT general controls, address emerging AI governance risks, and develop a structured approach to managing security exceptions when baseline requirements cannot immediately be met.

## The Problem

Interim CEO Marcus Hale asks: **How can we bring Husky Engines to a baseline level of compliance?**

## The Solution

To address this challenge, I will identify, assess, score and prioritize organizational risks, select and map appropriate controls, and design safeguards to mitigate those risks.

I will then technically implement selected controls, test their effectiveness, and automate compliance monitoring, evidence collection and configuration drift detection. The project will also establish a structured exception management process and reassess residual risk based on control testing results.

Together, these activities aim to establish a measurable, sustainable and defensible compliance baseline for Husky Engines.

## My role

I’m the GRC engineer on this solo project. I worked from the case evidence to write and score the risks, select controls, and document why they fit. The case provides the stakeholder perspectives; the assessment and design decisions are mine.

## How I approached it

I began by reviewing Husky Engines' case evidence to understand its business operations, critical systems, existing safeguards and areas of exposure.

Rather than attempting to address every identified risk, I focused on what was essential to maintaining secure, reliable business operations and establishing a defensible compliance baseline.

I assessed the selected risks using a NIST SP 800-30 Rev. 1-informed methodology, evaluating likelihood and business impact separately to prioritize 11 risks for treatment.

From there, I selected and mapped 14 foundational IT general controls using FISCAM and NIST SP 800-53, supplemented by 11 AI governance safeguards derived from NIST AI RMF 1.0.

## What the work shows so far

The clearest example is **RC-02**: Husky’s main AWS account had audit logging in only one of four regions in use. I mapped that risk to two controls because generating logs gives the team a record of what happened, while monitoring gives someone a chance to notice and act on it. The mapping gives Husky’s operators a clear objective for each control and gives a reviewer something specific to verify. It doesn’t show the gaps have been fixed or that risk has gone down. That takes implementation and test evidence.

## Tools, Frameworks & Methodologies

### Frameworks and Assessment Methodologies
- **GAO FISCAM (2026):** IT general control selection and evaluation.
- **NIST SP 800-53 Rev. 5:** Security and privacy control selection.
- **NIST AI RMF 1.0:** AI risk management and governance.
- **NIST SP 800-30 Rev. 1:** Risk assessment methodology.
- **5 × 5 Risk Matrix:** Semi-quantitative likelihood and impact scoring, with tailored risk thresholds.

### Software and Technical Tools
- **Microsoft Excel:** Risk register development and risk scoring.
- **Amazon Web Services (AWS):** Cloud infrastructure and security controls.
- **Terraform:** Infrastructure as code and configuration drift detection.
- **Python:** Automated compliance checks and evidence collection.
- **GitHub Actions:** Continuous compliance monitoring and automated workflows.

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

</details>
