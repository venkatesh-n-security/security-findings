# A05:2021 — Security Misconfiguration

- **Severity (example):** Medium — CVSS 5.3
- **CWE:** CWE-16
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
Default accounts, verbose errors, directory listing, missing security headers, unnecessary features/services, and CIS Benchmark deviations in lab systems.

## Lab reproduction
Compare configuration to CIS Benchmarks, check response headers, probe for default pages/consoles, and trigger errors to see stack traces.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Harden to CIS Benchmarks; disable defaults and unused features; generic error pages; set security headers (CSP, X-Content-Type-Options, Referrer-Policy); patch and re-assess regularly.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
