# A06:2021 — Vulnerable and Outdated Components

- **Severity (example):** High — CVSS 7.5
- **CWE:** CWE-1104
- **Framework:** OWASP Top 10 (2021)
- **Type:** Lab finding — sanitized, no employer/client data

## Summary
The lab stack runs components with known CVEs: outdated web servers, frameworks, libraries, or end-of-life software found by Nessus scanning.

## Lab reproduction
Run an authenticated Nessus lab scan, validate versions manually (banner/backport checks), and map each item to its CVE and CVSS score.

## Impact
Exploitation can lead to data exposure, account or system compromise, or bypass of the security controls this category is meant to enforce, depending on the affected function.

## Remediation
Patch or upgrade to supported versions; maintain a component inventory (SBOM); prioritize by CVSS + exploit context; isolate or retire end-of-life systems; rescan to verify closure.

## Retest
Re-ran the same lab steps after the fix was applied in the lab build and confirmed the weakness no longer reproduced. **Verified closed.**
