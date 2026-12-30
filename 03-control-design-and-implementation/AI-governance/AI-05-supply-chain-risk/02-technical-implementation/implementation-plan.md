# AI-05 | Implementation procedure

**Status:** Planned, not executed. This is the proposed operating procedure; it does not assert that Husky has implemented the safeguard. Any AWS/service capability requires scope, permissions and cost validation before deployment. Do not use employer data or live vehicle systems.

**Accountable control owner:** AI Engineering lead; Legal, Security and Safety review.

**Technology/process:** AI component inventory, supply-chain risk worksheet, provenance records.

**Frequency:** Before integration; on component/version/material change; annual reassessment.

## Procedure

1. Catalog components and versions/dependencies.
2. Obtain provenance, licenses, known limitations and supplier evidence.
3. Identify exposure and affected systems.
4. Score/record risks under approved methodology.
5. Obtain multidisciplinary review and assign treatments.

## Operating records

Keep the following: Component inventory, provenance/rights evidence, risk worksheet, review and risk treatment records.

For each cycle or occurrence, record control ID, scope/asset or record ID, policy version, operator, date/time (UTC), action, evidence reference, issue/exception ID, accountable reviewer, and follow-up status. If the required records are unavailable, record the limitation and escalate; do not mark the control complete solely from an assertion.

## Automation boundary

Manual judgment; automate metadata completeness and version reconciliation.

Implementation code, scripts, workflow definitions, and live results are intentionally left for the practitioner to build. Manual activities remain necessary for items requiring human approval, judgment or unavailable APIs.

[Control design](../01-control-design/README.md) · [Test plan](../03-control-testing/test-plan.md)

