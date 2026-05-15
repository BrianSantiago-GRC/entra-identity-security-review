# Conditional Access Design

## Purpose

Create a practical Conditional Access recommendation set based on identity security review findings.

## Evidence

Screenshot:

`screenshots/07-conditional-access-overview.png`

## Recommended Baseline Policies

| Policy | Purpose | Priority |
|---|---|---|
| Require MFA for administrators | Protect privileged accounts from account takeover | High |
| Require MFA for all users | Reduce credential compromise risk | High |
| Block legacy authentication | Reduce password-spray and basic auth exposure | High |
| Require MFA for device registration | Protect device onboarding from misuse | Medium |
| Require MFA for risky sign-ins | Add risk-based protection where licensing supports it | Medium |
| Emergency access account exception | Prevent tenant lockout during incidents | High |

## Design Notes

- Policies should be tested in report-only mode first when possible.
- Break-glass accounts should be documented and excluded carefully.
- Policies should be scoped by users/groups and reviewed before enforcement.
- Admin-focused policies should be prioritized before broad user policies.
- Legacy authentication blocking should be tested against business-critical apps.

## Limitation

Conditional Access requires the appropriate Entra licensing. If the tenant does not support Conditional Access deployment, this project should be described as a Conditional Access design and recommendation, not a live deployment.

