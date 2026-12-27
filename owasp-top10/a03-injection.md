# A03:2021 — Injection

- **Severity (example):** High — CVSS 8.6
- **CWE:** CWE-89 / CWE-79 / CWE-78
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
User input is interpreted as code or query logic: SQL injection, XSS, OS command injection, and LDAP injection in lab applications.

## Lab reproduction
Fuzz inputs with Burp Suite, confirm with boolean/error responses, and validate exploitability in the lab with SQLMap where relevant.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Parameterized queries / prepared statements; context-aware output encoding; allowlist validation; least-privilege accounts for database and OS commands.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
