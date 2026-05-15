# Admin Role Review

## Purpose

Document privileged role review thinking in Microsoft Entra.

## Evidence

Screenshot:

`screenshots/05-roles-and-administrators.png`

## Review Focus

Privileged roles matter because compromised administrator accounts can create major security and operational impact. A basic review should identify:

- who has privileged roles
- whether the role is still needed
- whether MFA is enforced for privileged access
- whether emergency access accounts are documented
- whether admin assignments are reviewed regularly

## Risk Areas

| Risk | Impact | Recommended Action |
|---|---|---|
| Too many global administrators | Larger compromise impact | Reduce standing privilege where possible |
| Admins without MFA | Higher account takeover risk | Require MFA for privileged users |
| No break-glass process | Possible lockout during enforcement | Document emergency access process |
| No recurring review | Privilege drift over time | Schedule periodic access reviews |

## Evidence Handling

The screenshot is a full roles and administrators page with organization name, current role assignment details, licensing detail, and tenant-specific posture information redacted.
