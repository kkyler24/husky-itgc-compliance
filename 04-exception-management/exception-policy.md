# Security exception procedure

**Status:** Proposed policy for the fictional Husky Engines portfolio; not an approved corporate standard.

## Requirement

A deviation from a documented control shall be explicitly scoped, time-limited, independently assessed, approved by authorized risk owners before use, monitored, and closed after remediation and retest. Exceptions shall not override mandatory legal, contractual or safety requirements. No automatic approval, renewal or risk acceptance is permitted.

## Lifecycle

1. **Request:** record exception ID, exact control requirement, identities, application/device/site/visit scope, business need, technical limitation, alternatives, corrective action, proposed safeguards, risk owner, and requested duration. Collect evidence of limitation; record assumptions separately.
2. **Assess:** use the existing project 1–5 likelihood × 1–5 impact method for the untreated scenario and expected residual exposure after proposed safeguards. Justify both dimensions. Confirm safeguard feasibility and safety implications; keep residual estimates provisional until tested. Do not automatically lower ratings because safeguards are proposed. Use existing register scoring bands; do not invent automatic impact floors. Any separate safety escalation is an approval gate, not a score change.
3. **Decide:** Fleet Operations risk owner and Security lead evaluate and sign; Product Safety concurrence is required for vehicle-related workflows. Compliance verifies scope, evidence, expiry and separation of duties. For high/critical or safety-related risks require executive risk acceptance (proposed interim CEO authority). Decisions are recorded on a linked issue and independently reviewed PR, with date, scope, score and approved duration. The proposed FuelPoint maximum is 30 calendar days after approval; other durations require a separately agreed policy decision. A pending, rejected, incomplete or expired request cannot authorize access.
4. **Implement:** only after approval and validation of safeguards. Application owner must enforce actual authorization and session limits independently of a reporting job. Keep baseline MFA enabled elsewhere.
5. **Monitor:** daily review of visit/session evidence, weekly exception register check, warnings 7 days before expiry, escalation of expired/incomplete/overdue/high-risk pending requests. Follow up with named owners. Preserve initial failure and exception status separately.
6. **Remediate:** deploy compatible FIDO2 MFA, validate individual enrollment and authentication, verify denied unauthorized access and session termination, record results and evidence.
7. **Close:** remove temporary permission, verify no residual exception access, obtain owner/security sign-off, record closure and retest references. Expiration alone is not proof of closure. No automatic extension; unresolved risk returns to assessment before any new decision.

## Evidence

Request and linked decision, approver authority, dated approval, verified safeguards, scope, risk rationale, weekly reports, visit/session logs, remediation, retest, closure. Preserve private originals and publish only sanitized lab artifacts. All synthetic decisions must be labeled.

Reference: [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) (tailoring and compensating safeguards); the durations, workflow and approval rules above are proposed organizational choices, not NIST mandates.
