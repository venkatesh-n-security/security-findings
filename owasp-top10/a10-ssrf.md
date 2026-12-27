# A10:2021 — Server-Side Request Forgery (SSRF)

- **Severity (example):** High — CVSS 8.2
- **CWE:** CWE-918
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
A server-side URL fetch in the lab can be pointed at internal/loopback addresses, reaching services that were never meant to be exposed.

## Lab reproduction
Supply internal lab addresses to the URL-fetch feature and observe the server fetching them; test redirect variants.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Allowlist destinations; block private/loopback ranges; re-resolve DNS at fetch time; disable unvalidated redirects; restrict the fetcher's network access.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
