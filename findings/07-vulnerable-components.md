# 07 — Vulnerable & Outdated Components (Vulnerability Management)

- **Severity (example):** High — CVSS 7.5+ (depends on CVE)
- **CWE:** CWE-1104 | **OWASP:** A06 Vulnerable & Outdated Components
- **Category:** Vulnerability Management / Network

## Summary
Vulnerability scanning (Nessus) of a lab network identified outdated services with known CVEs. This write-up shows the full VM lifecycle I follow: scan → validate → prioritize → remediate → verify closure.

## Process
1. Run an authenticated lab scan and export findings.
2. Remove false positives by manual validation (version / backport checks).
3. Prioritize with CVSS plus exploit context — critical + internet-facing first.
4. Track each item to a remediation owner and due date by severity.
5. Rescan to verify closure; reopen anything that reappears.

## Impact of not fixing
Known-CVE systems are the most common initial-access path — attackers scan for exactly these.

## Remediation
- Patch or upgrade to a supported version; isolate or remove end-of-life systems
- Where patching is delayed: compensating controls (segmentation, WAF, disable the service) and a documented risk acceptance with an expiry date

## Retest
Closure rescan shows the CVEs no longer present. **Verified closed.**
