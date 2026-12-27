# Security Findings — Lab Portfolio

Sanitized, lab-based finding write-ups based on the vulnerability types I test for in my penetration testing work: web application, API, network, and thick-client assessments, and vulnerability management.

> **Important:** Every finding here is from a personal lab / intentionally vulnerable application or is a generic template. No employer, client, host, IP, URL, credential, or real scan data is included — ever.

## Findings Index

| # | Finding | Severity (example) | CWE |
|---|---------|--------------------|-----|
| 01 | [SQL Injection](findings/01-sql-injection.md) | High | CWE-89 |
| 02 | [Cross-Site Scripting (XSS)](findings/02-cross-site-scripting.md) | Medium | CWE-79 |
| 03 | [IDOR / Broken Object Level Authorization](findings/03-idor-broken-authorization.md) | High | CWE-639 |
| 04 | [Server-Side Request Forgery (SSRF)](findings/04-ssrf.md) | High | CWE-918 |
| 05 | [Authentication Bypass](findings/05-authentication-bypass.md) | High | CWE-287 |
| 06 | [Security Misconfiguration — CIS Benchmark Deviations](findings/06-security-misconfiguration-cis.md) | Medium | CWE-16 |
| 07 | [Vulnerable & Outdated Components (Vulnerability Management)](findings/07-vulnerable-components.md) | High | CWE-1104 |

## OWASP Top 10 (2021) Findings
Full lab finding set for every OWASP Top 10 category — see [`owasp-top10/README.md`](owasp-top10/README.md):
A01 Broken Access Control · A02 Cryptographic Failures · A03 Injection · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable & Outdated Components · A07 Authentication Failures · A08 Software & Data Integrity Failures · A09 Logging & Monitoring Failures · A10 SSRF

## How I work a finding
1. Validate manually (Burp Suite Professional / OWASP ZAP) — never report a scanner hit unverified
2. Rate with CVSS, map to CWE / MITRE ATT&CK where relevant
3. Write clear reproduction steps, impact, and remediation guidance
4. Retest after the fix and verify closure
