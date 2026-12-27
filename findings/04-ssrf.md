# 04 — Server-Side Request Forgery (SSRF)

- **Severity (example):** High — CVSS 8.2
- **CWE:** CWE-918 | **OWASP:** A10 SSRF
- **Category:** Web Application / API

## Summary
A lab feature that fetched a user-supplied URL from the server did not validate the destination, allowing requests to internal / loopback addresses from the server itself.

## Lab reproduction
1. Find a URL-fetch parameter (image import / webhook / preview feature).
2. Supply a loopback / internal lab address (e.g. `http://127.0.0.1/admin` on the lab host).
3. Observe the server fetching and returning / acting on the internal response.
4. Test redirect and DNS-rebinding variants in the lab.

## Impact
Access to internal services and cloud metadata endpoints, internal network scanning, and bypass of network segmentation.

## Remediation
- Allowlist permitted destinations (scheme, host, port)
- Block private / loopback / link-local ranges and re-resolve DNS at fetch time
- Disable redirects to unvalidated locations
- Run the fetching component with minimal network privileges

## Retest
Internal addresses are rejected after the fix; legitimate external fetches still work. **Verified closed.**
