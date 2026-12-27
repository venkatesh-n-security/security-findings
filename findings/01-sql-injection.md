# 01 — SQL Injection

- **Severity (example):** High — CVSS 8.6
- **CWE:** CWE-89 | **OWASP:** A03 Injection
- **Category:** Web Application / API

## Summary
A user-supplied parameter in a lab application was passed into a SQL query without parameterization, allowing the query logic to be altered through the input field.

## Lab reproduction
1. Identify an input reflected in a database-backed response (search / ID parameter).
2. Submit a single quote (`'`) and observe a database error / abnormal response.
3. Confirm with a boolean pair (`' AND '1'='1` vs `' AND '1'='2`) and differing responses.
4. Use SQLMap against the lab target to confirm exploitability in the lab only.

## Impact
An attacker could read, modify, or delete database contents, and in some configurations bypass authentication — leading to full data compromise of the application.

## Remediation
- Use parameterized queries / prepared statements for all database access
- Apply least-privilege database accounts (no admin rights for the app user)
- Validate input server-side with allowlists where practical
- Never use input validation or WAF rules as the only defense

## Retest
Re-ran the boolean pair and SQLMap against the patched lab build — queries are parameterized, payloads return identical safe responses. **Verified closed.**
