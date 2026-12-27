# A02:2021 — Cryptographic Failures

- **Severity (example):** High — CVSS 7.5
- **CWE:** CWE-327 / CWE-319
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
Sensitive data is exposed through weak or missing encryption: plaintext transmission, weak TLS configuration, unsalted/fast password hashing, or secrets stored in clear text.

## Lab reproduction
Review TLS with testssl/Nmap scripts, inspect lab traffic in Wireshark for plaintext protocols, and check how the lab app stores passwords and tokens.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Enforce TLS 1.2+ with strong ciphers and HSTS; encrypt sensitive data at rest; hash passwords with bcrypt/Argon2 + salt; manage keys centrally and rotate them.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
