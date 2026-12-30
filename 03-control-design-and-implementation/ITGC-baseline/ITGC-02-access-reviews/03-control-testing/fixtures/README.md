# Synthetic access review fixtures

All identifiers, roles, dates, permission assignments and approval records here are invented for the fictional Husky lab. They are not actual access evidence. Compare snapshots from 2027-01-01 and 2027-01-15 with approved entitlements valid at 2027-01-15T12:00:00Z. Test the entire small population. Collect separate live lab snapshots later.

- identities.csv: identity and employment state.
- approved-entitlements.csv: mock approved desired access (explicit owner, approval reference, validity dates).
- previous-actual-entitlements.csv and current-actual-entitlements.csv: observed-like simulation of effective assignments with grant source.
- review-decisions.csv: synthetic owner certification decisions; no automatic approvals.

Normalize identity, application/account, and permission across sources; resolve group-derived assignments before comparison. Scope and effective permission matter: permission-set names alone do not prove effective privilege. In live AWS use IAM Identity Center account assignments and identity store group membership, assess attached policies and other IAM access paths separately. Compare previous → current for added/removed permissions and current → approved for unauthorized/missing or expired access. Report terminated identities and owner-review completeness. An added grant is not inherently improper if approved. Missing or incomplete population data is INCONCLUSIVE. Human owner signs review and confirms removals. Do not change access by script.

Expected observations: identity 001 retains approved developer access and gains an unapproved admin permission; 002 lacks approved read-only access; 003 gains a valid newly approved grant; 004's prior access is removed after termination; 005 still has terminated-user access; 006 has an expired approval; 007 has compliant group-derived access. Verify review decisions separately.

References: [ListAccountAssignments](https://docs.aws.amazon.com/singlesignon/latest/APIReference/API_ListAccountAssignments.html), [ListGroupMemberships](https://docs.aws.amazon.com/singlesignon/latest/IdentityStoreAPIReference/API_ListGroupMemberships.html).
