# A09:2021 — Security Logging and Monitoring Failures

- **Severity (example):** Medium — CVSS 5.3
- **CWE:** CWE-778
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
Security events are not logged, not alerted, or logs lack the detail to investigate — failed logins, privilege changes, and attacks go unnoticed in the lab.

## Lab reproduction
Perform failed logins and a small lab attack sequence, then review what was logged and whether any alert fired.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Log authentication, access-control failures, and input-validation errors with user/context; centralize logs; alert on attack patterns; test detection with a retest.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
