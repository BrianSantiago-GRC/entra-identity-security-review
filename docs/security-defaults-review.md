# Security Defaults Review

## Purpose

Document the tenant's Security Defaults posture and explain why it matters for baseline identity protection.

## Evidence

Screenshot:

`screenshots/04-security-defaults.png`

## Observed State

Security Defaults were reviewed from the Microsoft Entra admin experience. The screenshot shows the Security Defaults setting and confirms the baseline posture without exposing tenant-specific details.

## Why This Matters

Security Defaults provide baseline protections such as requiring stronger authentication behavior and reducing common identity attack paths. In smaller or lower-license environments, Security Defaults can provide a practical identity protection baseline when advanced Conditional Access controls are not available.

## Review Notes

- Confirm whether Security Defaults are enabled or disabled.
- Confirm whether Conditional Access policies are being used instead.
- Avoid mixing Security Defaults and Conditional Access claims unless the tenant configuration actually supports it.
- Document licensing limitations honestly.

## Recommendation

Maintain Security Defaults where Conditional Access is not licensed or implemented. If Conditional Access is available, document a policy design that covers admin MFA, user MFA, legacy authentication blocking, and emergency access account exceptions.

