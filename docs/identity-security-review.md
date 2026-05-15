# Identity Security Review

## Objective

Review Microsoft Entra identity security controls and document evidence that supports operational cybersecurity and GRC readiness.

## Review Areas

| Area | Reviewed | Evidence |
|---|---:|---|
| Tenant overview | Yes | `screenshots/01-entra-admin-overview.png` |
| Active users / test accounts | Yes | `screenshots/02-active-users-test-accounts.png` |
| Authentication methods | Yes | `screenshots/03-authentication-methods.png` |
| Security Defaults | Yes | `screenshots/04-security-defaults.png` |
| Roles and administrators | Partial | `screenshots/05-roles-and-administrators.png` |
| Sign-in logs | Yes | `screenshots/06-sign-in-logs.png` |
| Conditional Access | Yes | `screenshots/07-conditional-access-overview.png` |
| My Access / access review context | Yes | `screenshots/10-my-access-overview.png` |

## Review Summary

The review focused on identity controls that commonly matter in security operations and compliance support:

- whether baseline MFA/security protections are enabled
- whether users and groups are structured clearly
- whether privileged roles are visible and reviewed
- whether sign-in activity can be reviewed for authentication events
- whether Conditional Access policies are available or should be recommended
- whether access review documentation can support audit readiness

## Evidence Handling

All screenshots were redacted before being used in the project. Redactions removed organization identifiers, tenant details, user names, usernames, domains, counts, and alert details where appropriate.

## Analyst Notes

Identity security reviews are valuable because many incidents begin with credential compromise, excessive access, weak MFA posture, or unmanaged privileged roles. A practical review does not need to be overbuilt. It should clearly show what was reviewed, what risk exists, and what remediation is recommended.

