# Exception automation and session test specification

**Status:** designed, not implemented or tested. All scripts, workflows and app-simulation code are reserved for the learner.

## Two separate layers

| Layer | Responsibility |
| --- | --- |
| Application/authorization service | Real-time visit-scoped grants, hard 30-minute limit, release-triggered revocation, denial after expiry/release, audit events. For this portfolio use a safe simulated application or fixture; no connection to actual vehicles. |
| Governance automation (Python + GitHub Actions) | Validate requests, recompute scores, flag missing/unauthorized approval, expiry, overdue reviews, safeguard evidence, pending high-risk queue. Check sanitized session logs for violations; create evidence report. Does not grant/revoke live access or approve risk. |

An expiry report cannot prove revocation; inspect explicit application authorization results. A 30-day exception and a 30-minute individual visit session are independent clocks. Compare UTC instants; deny at or after expiry, and at release. Require a fresh approved authorization on legitimate extension; never autoextend. If collection fails or event linkage is missing, report INCONCLUSIVE, not PASS. Log failed and inconclusive checks and retain reports.

## Inputs and outputs

Exception register, scoped approval record, approved risk rating and safeguards, review date, visit and session event log (session/visit/identity/device/vehicle IDs, grant time, permitted actions, release time, expiry time, revocation time/reason, post-termination request outcome). Inputs clearly identify live lab vs synthetic. Report UTC run date, IDs, source and scope, expected/observed, status, evidence location, owner and next action. Generate a weekly review queue and evidence artifacts; daily session-log checks as available. Schedule is a monitoring aid, not a real-time access control.

## Acceptance and negative tests

| Test | Expected result |
| --- | --- |
| EXC-01 pending or incomplete request | No exception authorization; flag pending/missing fields. |
| EXC-02 approved request with valid scope/dates/verified safeguards | Report APPROVED ACTIVE EXCEPTION, not baseline PASS. |
| EXC-03 wrong scope, missing authority, inconsistent score, expired request | Flag and deny reliance on exception; escalate. |
| EXC-04 seven days or fewer before expiry; overdue review | Reminder/overdue result and owner follow-up. |
| EXC-05 release before 30 minutes | Server denies subsequent requests; record release and revocation. |
| EXC-06 no release, 30-minute absolute limit reached | Server denies subsequent requests even if credential/key remains present. |
| EXC-07 wrong visit, role or device; attempted replay after closure | Deny and record. |
| EXC-08 session event missing or malformed | INCONCLUSIVE; request missing evidence. |
| EXC-09 remediated FIDO2 authentication, old path disabled, scope/timeout verified | Retest baseline MFA and access, human closure sign-off. |
| EXC-10 expired exception but an access session still works | FAIL; escalate and confirm removal, do not call expired closed. |

Collect initial failures and retest evidence, preserve human approval history, use temporary least-privilege lab credentials, and do not publish real logs or sensitive data. Test example dates are synthetic and fixed for reproducibility. [NIST session guidance](https://pages.nist.gov/800-63-4/sp800-63b.html).
