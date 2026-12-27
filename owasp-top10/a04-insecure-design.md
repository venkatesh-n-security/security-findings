# A04:2021 — Insecure Design

- **Severity (example):** Medium — CVSS 6.5
- **CWE:** CWE-209 / CWE-256
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
The flaw is in the design, not one line of code: missing business-logic controls such as no rate limit on OTP/coupon use, unlimited purchase quantity, or recovery flows that leak account existence.

## Lab reproduction
Walk the lab workflow end-to-end and abuse the logic: repeat a one-time action, exceed intended limits, and compare responses for valid vs invalid accounts.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Threat-model the feature before building; enforce server-side business limits and rate limiting; use generic responses in recovery flows; add abuse-case tests.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
