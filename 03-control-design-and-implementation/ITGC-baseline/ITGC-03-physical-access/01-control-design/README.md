# ITGC-03 | Third-party vehicle physical access

> Proposed control design for the Husky Engines case study. Governance roles, tools, thresholds, and frequencies are design decisions for review, not existing facts or universal framework mandates.

| Control attribute | Description |
| --- | --- |
| **References** | FISCAM AC.04.01.06 |
| **Control type** | Preventive/detective |
| **Proposed technology/process** | Named attendant identities; vehicle-bound release tablet; time-limited credential and fuel-card custody log (proposed capabilities) |
| **Control objective** | Restrict vehicle access to authorized FuelPoint personnel during refueling and related permitted activities. |
| **Proposed control requirements** | Husky Engines shall restrict FuelPoint access to authorized named attendants and permitted refueling, inspection and release tasks. Access credentials shall be single-use or time-limited for each approved visit, with no shared reusable code; vehicle release shall be individually attributable, logged and restricted to authorized personnel. Fuel cards shall be secured and transaction restrictions and reconciliation enforced. |
| **Proposed control owner** | Fleet Operations; FuelPoint site supervisor |
| **Scope** | Authorized fuel attendants, refueling/inspection/release activities and fuel cards |
| **Frequency** | Each visit; daily reconciliation; quarterly access review |
| **Expected evidence** | Procedure, authorized roster, visit/release log, credential expiry evidence, card custody and reconciliation records |

## Associated risk

### RC-11: Inadequate third-party vehicle access management

**Inherent risk:** **15/25 · High**  
**Registered risk owner:** Fleet Operations lead (role proposed) · Fleet Operations

**Risk statement (from the risk register):** Inadequate third-party physical access controls, static access credentials, insufficient access monitoring, and inadequate fuel card security could result in unauthorized vehicle access, component tampering, fraudulent transactions, or unauthorized vehicle release. These events could compromise vehicle integrity and operational safety, resulting in potential physical harm, financial loss, operational disruption, legal liability, and reputational damage.

**Supporting case evidence:** Case Part 3, FuelPoint procedure v1 (2025) and agreement: install-set keypad code sent by onboarding email; attendants fuel, inspect and release trucks via tablet; fuel cards kept at register. Audit on 30 days’ notice. ASM-001–003 are simulation assumptions, not findings.

## Implementation and assessment

- [Implementation procedure](../02-technical-implementation/implementation-plan.md)
- [Control test plan](../03-control-testing/test-plan.md)
- [Automation scope](../../../implementation-and-testing-plan.md#automation-scope)

**Automation boundary:** Manual-led: physical access and visit controls; linked exception monitoring only. Simulate session evidence; no real vehicle testing.

**References:** [GAO/CIGIE FISCAM (2026)](https://www.gao.gov/products/gao-26-108633)

[Risk register](../../../../01-risk-management/risk-register.md) · [Control mapping register](../../../../02-control-mappings/control-mapping-register.md) · [Explore Husky case files](https://github.com/kkyler24/husky-engines-case-study)

## Approved build scope

FuelPoint exception and proposed just-in-time application sessions: see [EXC-001](../../../../04-exception-management/EXC-001-fuelpoint-tablet-mfa.md). A named attendant receives visit-scoped application access, maximum 30 minutes, revoked server-side on release or expiry, whichever is earlier. The case establishes neither tablet MFA nor automatic revocation; these are design assumptions and safe simulated tests only. No interruption of physical safety procedures.
