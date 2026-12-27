# 05 — Authentication Bypass

- **Severity (example):** High — CVSS 8.5
- **CWE:** CWE-287 | **OWASP:** A07 Identification & Authentication Failures
- **Category:** Web Application / Thick Client

## Summary
In a lab application, an authentication flow could be bypassed by manipulating the login response / step sequence — the client trusted a client-side success state instead of a server-validated session.

## Lab reproduction
1. Capture a failed login response in Burp Suite.
2. Intercept and modify the response / skip to a post-login step as the lab scenario allows.
3. Observe access to authenticated functions without valid credentials.
4. Also test: default credentials, missing rate limiting, and session fixation in the lab build.

## Impact
Full account / application compromise without any valid credential.

## Remediation
- Validate every authentication decision server-side; never trust client state
- Enforce MFA where supported, rate limiting, and account lockout
- Remove default credentials; force change on first login
- Regenerate session IDs after login and privilege changes

## Retest
Modified responses no longer grant access; direct post-login URLs redirect to login. **Verified closed.**
