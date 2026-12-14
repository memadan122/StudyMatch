# Security and privacy review (v1.0)

Daniel and Liam reviewed StudyMatch against the OWASP Top 10 (2021) in Sprint 4, before the v1.0 release. They also ran `npm audit` on both the client and the server.

## Summary

- **High-risk findings:** none.
- **Medium-risk findings:** two, both fixed in v1.0.
- **Package audit:** no high or critical vulnerabilities at release.

## Findings and fixes

| # | Finding | Risk | Fix | Status |
|---|---|---|---|---|
| 1 | No rate limit on the sign-in and code routes, so codes could be guessed by repeated requests | Medium | Rate limits added on sign-in and message routes. Codes expire after ten minutes. | Fixed in v1.0 |
| 2 | Missing security headers | Medium | Helmet added to set the standard security headers | Fixed in v1.0 |

## OWASP Top 10 checklist

| Category | How StudyMatch handles it |
|---|---|
| A01 Broken access control | Every group, message and session route checks that the student is a member. Integration tests cover each permission check. |
| A02 Cryptographic failures | Passwords hashed with bcrypt. All traffic over HTTPS. Secrets kept in environment settings, never in the repository. |
| A03 Injection | All input checked with Zod before it reaches the database. Prisma uses parameterised queries. |
| A04 Insecure design | Private-until-accepted profiles were designed in from Sprint 1. A report button and admin queue handle misuse. |
| A05 Security misconfiguration | Security headers set with Helmet. CORS limited to the front-end address. |
| A06 Vulnerable and outdated components | `npm audit` runs in CI, and package updates were reviewed each sprint. |
| A07 Identification and authentication failures | Sign-up only for allowed university email domains, one-time codes, rate limits, and login tokens that expire after seven days. |
| A08 Software and data integrity failures | Merging into `main` needs passing CI and a review. Deploys run only from `main`. |
| A09 Security logging and monitoring failures | Sign-in failures, reports and admin actions are logged on the server. |
| A10 Server-side request forgery | The API makes no requests to addresses supplied by users. |

## Privacy

Data collection follows the Australian Privacy Principles:

- **Only what's needed:** email, first name, units, free times, study style and goals. No phone numbers, addresses or student ID numbers.
- **Private until accepted:** before a match is accepted, other students see only a first name, shared units and a study-style tag.
- **A clear privacy notice** on the sign-up page explains what's collected and why.
- **Full deletion on request:** Settings, then Delete account, removes all personal data within 24 hours.
