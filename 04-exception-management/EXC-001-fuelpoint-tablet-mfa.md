# EXC-001 | FuelPoint temporary MFA deviation

**Request status: PENDING APPROVAL.** Portfolio scenario agreed for design; not approved operational access.

| Attribute | Proposed scope |
| --- | --- |
| Requestor | FuelPoint site supervisor |
| Controls | ITGC-01 (MFA); ITGC-03 (third-party vehicle physical access) |
| Risk links | RC-01, RC-11 (existing mappings) |
| System | FuelPoint fueling/inspection/release tablet application only |
| Population | Individually named, authorized attendants; specific approved sites, devices and visits |
| Requested deviation | Temporarily permit individually authenticated tablet sessions without the required MFA |
| Business reason | Maintain timely fueling/inspection during the transition to compatible individually assigned hardware MFA; avoid personal devices |
| Duration | Maximum 30 calendar days from approval; approval and expiry timestamps not yet assigned |
| Expected service time | About 20 minutes; hard session/authorization limit 30 minutes from grant |
| Remediation | Enroll individually bound FIDO2 security keys with required PIN or biometric user verification on supported authorized tablets |
| Risk owner | Fleet Operations (proposed); Security, Product Safety, Compliance and executive approval per policy |

## Evidence and assumptions

[Case Exhibit C: FuelPoint procedure](https://github.com/kkyler24/husky-engines-case-study/blob/main/exhibits/fuelpoint.md) documents arrival, installation-set keypad code, recording gallons on a tablet, checking tires/leaks/trailer lights, and tablet Release. Fuel cards are held at the site register. It does not identify the app's authentication method, token capabilities, hardware compatibility, biometric enrollment or session expiry. For this exercise, assume the tablet uses individual password-only sign-in and lacks currently configured FIDO2; confirm actual capabilities before any approval. No new AWS exception, no personal device requirement, no real vehicle access, and no source-system updates. The project extends the MFA objective to this in-scope application; the existing AWS-specific rule stays intact.

## Proposed application access standard

All named FuelPoint attendants must authenticate using individual MFA before obtaining a visit-scoped authorization on an approved tablet. Access is limited to recording fuel volume, documenting inspections and submitting the authorized release; no admin, source, deployment, broader fleet or customer-portal permissions. During EXC-001 only, the second factor may be absent if the request is valid, approved and all interim safeguards are verified.

The application grants temporary access only for the assigned visit, vehicle and permitted tasks, after validating the attendant, authorized endpoint and active visit. Normal turnaround target is 20 minutes; absolute maximum is 30 minutes from grant. Release or expiry, whichever comes first, invalidates the server-side session and visit authorization. Subsequent requests, including replay of old tokens, must be rejected. Inactivity timeout may be shorter and should be documented during design. Key removal alone does not prove logout or revoke existing tokens. The app/identity layer must invalidate session and downstream authorization. Do not rely on a GitHub scheduled job for real-time enforcement. If more time is required, the site supervisor must initiate a new separately authorized, logged visit/session after safety checks; no silent extension. The physical safety procedure stays independent of the access timer; a timeout must never force vehicle movement or bypass safety checks.

## Interim compensating safeguards

- Named individual credentials and authorized site-managed tablet; no shared application account.
- Visit/vehicle-scoped least privilege and maximum duration; server-side revocation on release or timeout.
- Site supervisor confirms authorization and escalates exceptional servicing; apply existing physical safety procedures.
- Log authentication, grant, permitted actions, attempted out-of-scope actions, release, expiry and subsequent denied access; reconcile visit/fueling records daily and investigate anomalies.
- Protect keypad credential and fuel card custody through ITGC-03; they are not MFA factors merely because the user possesses or knows them.
- Remove access when attendant leaves or site reassignment occurs; provide owner-approved alternative safe operating procedures if access cannot be granted.

These safeguards are proposed and not presumed comparable to MFA. Assess their availability and residual risk before approval. A valid exception remains a deviation, not a technical PASS.

## Risk and approval

Record inherent and expected residual likelihood/impact separately using the approved risk methodology, justify both, and record actual rating and authorization only after review. No approval or risk acceptance manufactured. Proposed reviewers: Fleet Operations risk owner, Tom Lindqvist (Security), Priya Raman (Product Safety), Joanne Bright (Compliance completeness check), and Marcus Hale (executive acceptance for safety-related exposure). Named roles are based on case; approval authority is a proposed design choice. Approvers verify evidence of the limitation, scope, safeguards and migration timeline.

## Closure

FIDO2 key with required user verification (PIN or enrolled fingerprint) is the permanent remediation, not a permanent exemption. Confirm compatible application/endpoints, individual registration, successful authenticated visit, denial without the required factors, least privilege, release revocation, maximum-duration expiry, and no access through the old method. Verify all scoped users, obtain approval of retest evidence, remove the temporary allowance and close the record. Keep technical results distinct from exception lifecycle state.

References: [NIST SP 800-63B-4 session and authenticator guidance](https://pages.nist.gov/800-63-4/sp800-63b.html), [YubiKey Bio FIDO2 authentication](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-bio-specifics.html). These establish general technology behavior, not the actual Husky application integration.
