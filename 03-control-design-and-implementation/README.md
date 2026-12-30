# 3. Control Design and Implementation

I’m turning the selected controls into rules Husky Engines could put into practice. That means defining who owns each control, what it should do, and what evidence would show it’s working.

## Control lifecycle

- **Control design:** Define the scoped rule, ownership, frequency, and evidence requirements.
- **Technical implementation:** Demonstrate selected controls using Terraform and an isolated, temporary AWS sandbox.
- **Control testing:** Test whether the selected control works and capture passing and failing evidence.
- **Compliance automation:** Use repeatable checks and record what each run found.

Each individual control folder is the home for its own lifecycle deliverables. Each control contains four folders: `01-control-design`, `02-technical-implementation`, `03-control-testing`, and `04-compliance-automation`. Shared infrastructure and checks may be referenced across controls; GitHub Actions workflow files live in `.github/workflows/`.

## Control groups

- [ITGC baseline (14 controls)](./ITGC-baseline/README.md)
- [AI governance (11 safeguards)](./AI-governance/README.md)

Individual control IDs, source references and objectives come from the [control mapping register](../02-control-mappings/control-mapping-register.md). These describe selected safeguards, not evidence that the safeguards have been implemented or are operating effectively.

[Back to Project Deliverables](../README.md#project-deliverables)

## Implementation and testing resources

- [Implementation and testing plan](./implementation-and-testing-plan.md): adaptation of the original workbook, automation candidates and evidence tracking.
- [Control test register](../05-audit-and-reporting/control-test-register.csv): all 25 safeguards, planned criteria and NOT TESTED status.
- [Findings register](../05-audit-and-reporting/findings-register.csv): blank template for genuine findings.

The individual design and procedure specifications are proposed, not evidence of deployment. Technical code, automated checks and results are intentionally left for the practitioner to develop.
