# Findings and Recommendations

Purpose: summarize what was reviewed, what was found, and what should be improved.

## Scope

Reviewed identity security controls in a lab or sanitized Microsoft Entra environment, including MFA posture, Security Defaults, users/groups, admin roles, sign-in log availability, and Conditional Access recommendations.

## Findings

| ID | Area | Finding | Risk | Priority |
|---|---|---|---|---|
| F-01 | MFA / Authentication | MFA posture reviewed for test users. | Accounts without MFA are more exposed to credential compromise. | High |
| F-02 | Admin Roles | Admin role assignments should be limited and reviewed regularly. | Excessive privilege increases account takeover impact. | High |
| F-03 | Sign-In Logs | Sign-in logs should be reviewed for failed logons, unusual locations, and risky behavior. | Missed suspicious activity can delay response. | Medium |
| F-04 | Conditional Access | Conditional Access policy design should require MFA for privileged access and block legacy authentication where licensing allows. | Weak access policy increases identity risk. | Medium |

## Recommendations

- Keep MFA enforced for all users where possible.
- Review admin role assignments on a recurring schedule.
- Maintain at least one documented break-glass account process.
- Review sign-in logs for failed logons and unusual patterns.
- Use Conditional Access policies when licensing supports it.
- Document exceptions and remediation actions.

## Screenshot Evidence

Screenshot saved as:

`screenshots/09-findings-and-recommendations.png`
