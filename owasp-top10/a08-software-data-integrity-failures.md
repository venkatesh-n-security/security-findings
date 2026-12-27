# A08:2021 — Software and Data Integrity Failures

- **Severity (example):** Medium — CVSS 6.8
- **CWE:** CWE-829 / CWE-565
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
The application trusts unsigned or unverified updates, plugins, or serialized data — allowing tampered code or data to be accepted in the lab.

## Lab reproduction
Check whether the lab app verifies signatures/checksums on updates or imports, and whether it deserializes untrusted data.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Verify signatures and checksums for updates and dependencies; avoid untrusted deserialization; use integrity checks (SRI) for CDN assets; sign CI/CD artifacts.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
