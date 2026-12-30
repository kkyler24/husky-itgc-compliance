# ITGC-01 | Multi-factor authentication

**Source reference:** NIST IA-2(1), IA-2(2)

**Mapped risk(s):** RC-01

## Control objective

Require MFA for in-scope human sign-ins, including privileged and non-privileged accounts.

See the [Control Mapping Register](../../../../02-control-mappings/control-mapping-register.md) and [Risk Register](../../../../01-risk-management/risk-register.md) for the assessed exposures and mapping rationale.

## Current design decisions

- **Authentication rule:** Require MFA for every new in-scope human sign-in, including privileged and non-privileged users.
- **Proposed technology:** AWS IAM Identity Center using its built-in identity store for workforce single sign-on. This is a design assumption for the fictional case, not evidence of the existing environment.
- **Known case evidence:** The Fleet Operations Platform and source code repository use passwords only. The existing identity provider is not specified; AWS administrative MFA status and application/repository federation compatibility are unverified.

The control scope, treatment of non-human identities, formal control ownership, enrollment and recovery process, implementation method, exception criteria and evidence/test specifications will be completed during control design. No implementation, operating effectiveness or residual-risk reduction is asserted.

[Back to ITGC baseline](../../README.md)
