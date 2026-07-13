# Microsoft Entra ID Security Review

**A redacted identity-control walkthrough connecting Microsoft 365 support work to access, authentication, and audit evidence.**

## Problem, Action, Result

**Problem:** Identity risk is spread across user accounts, authentication methods, tenant defaults, privileged roles, sign-in records, and access-review processes.

**Action:** I walked through a Microsoft Entra tenant, captured sanitized administrative views, reviewed the available identity controls, and documented findings and recommended next steps.

**Result:** This repository provides a repeatable review path for a support, IAM, security, or compliance conversation. It demonstrates evidence collection and control reasoning; it does not claim that every recommended policy was deployed.

## 90-Second Review

1. Read [`docs/identity-security-review.md`](docs/identity-security-review.md).
2. Inspect the [Security Defaults](screenshots/04-security-defaults.png) and [roles](screenshots/05-roles-and-administrators.png) evidence.
3. Review [`docs/findings-and-recommendations.md`](docs/findings-and-recommendations.md).
4. Check the [`access-review checklist`](evidence/access-review-checklist.md).

## Evidence Map

| Evidence | What it shows | Boundary |
|---|---|---|
| [Tenant overview](screenshots/01-entra-admin-overview.png) | Access to and navigation of the Entra admin surface | Redacted portfolio tenant context |
| [Active users](screenshots/02-active-users-test-accounts.png) | User-review surface and test-account context | No production user details shown |
| [Authentication methods](screenshots/03-authentication-methods.png) | Authentication configuration review surface | Does not prove organization-wide MFA adoption |
| [Security Defaults](screenshots/04-security-defaults.png) | Baseline protection setting review | Point-in-time configuration evidence |
| [Roles and administrators](screenshots/05-roles-and-administrators.png) | Privileged-role review surface | Does not claim privileged-access program ownership |
| [Sign-in logs](screenshots/06-sign-in-logs.png) | Sign-in review location and fields | The capture does not contain a populated incident event |
| [Conditional Access](screenshots/07-conditional-access-overview.png) | Policy design surface and licensing context | Recommendations, not deployment ownership |
| [Access-review checklist](screenshots/08-access-review-checklist.png) | Rendered portfolio documentation | Generated from the Markdown workflow, not a live tool |
| [Findings](screenshots/09-findings-and-recommendations.png) | Rendered findings summary | Recommendations require owner validation |
| [My Access](screenshots/10-my-access-overview.png) | End-user access-review surface | Redacted portfolio context |

## Skills Demonstrated

Microsoft Entra ID | Microsoft 365 | identity lifecycle | MFA posture | Security Defaults | admin-role review | sign-in review | Conditional Access concepts | least privilege | access-review documentation

## Scope Boundary

This is a portfolio identity-security review using sanitized evidence. It does not represent enterprise IAM ownership, a production Conditional Access rollout, privileged identity management administration, or proof that remediation was implemented.

## Interview Summary

> I reviewed the identity-control surfaces that support teams and junior security analysts touch most often: users, authentication methods, baseline protections, privileged roles, sign-in records, and access-review evidence. I documented what each screen could support, separated observed settings from recommendations, and preserved the limits of the evidence.
