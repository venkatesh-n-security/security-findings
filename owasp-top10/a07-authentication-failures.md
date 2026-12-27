# A07:2021 — Identification and Authentication Failures

- **Severity (example):** High — CVSS 8.5
- **CWE:** CWE-287 / CWE-307
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
Weak login defenses: no rate limiting or lockout, default credentials, weak session handling, session fixation, and missing MFA in the lab application.

## Lab reproduction
Attempt repeated lab logins to test lockout, try default credentials, and check whether the session ID changes after login.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Rate limiting + lockout, MFA, strong password policy with breached-password screening, secure session cookies, and session regeneration after login.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
