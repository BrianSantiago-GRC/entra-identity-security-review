# Access Review Checklist

Purpose: document a simple identity/access review using lab or sanitized data.

Do not include real employer users, tenant IDs, private domains, or confidential access data.

| User | Role / Group | Access Needed? | Risk Notes | Decision | Remediation Action |
|---|---|---:|---|---|---|
| test.user1 | Standard user | Yes | Normal access | Keep | None |
| test.user2 | Standard user | Yes | Verify MFA registration | Keep with follow-up | Confirm MFA method |
| admin.test | Admin role | Review | Privileged access requires stronger control | Review | Require MFA / document break-glass exception |

## Review Questions

- Are admin roles limited to only users who need them?
- Are test users separated from admin users?
- Are MFA/authentication methods reviewed?
- Are inactive or unnecessary accounts identified?
- Are risky permissions documented with a remediation action?

## Screenshot Evidence

Screenshot saved as:

`screenshots/08-access-review-checklist.png`
