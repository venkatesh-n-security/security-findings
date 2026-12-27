# A01:2021 — Broken Access Control

- **Severity (example):** High — CVSS 8.1
- **CWE:** CWE-200 / CWE-639
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
Users can act outside their intended permissions: accessing other users' records (IDOR/BOLA), privilege escalation, or forced browsing to authenticated/admin pages.

## Lab reproduction
Log in as a low-privilege lab user, request another user's object by changing its ID, and browse directly to restricted lab URLs. Any 200 response with another user's data or an admin function confirms the finding.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Server-side authorization check on every request and every object; deny by default; disable directory listing; log and alert on repeated access-control failures; add negative tests.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
