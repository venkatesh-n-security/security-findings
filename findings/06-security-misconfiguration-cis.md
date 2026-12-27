# 06 — Security Misconfiguration (CIS Benchmark Deviations)

- **Severity (example):** Medium — CVSS 5.3
- **CWE:** CWE-16 | **OWASP:** A05 Security Misconfiguration
- **Category:** Azure / System Hardening

## Summary
A lab Azure / system configuration review against CIS Benchmarks found common deviations: overly permissive network rules, missing logging, weak password / lockout settings, and unnecessary services enabled.

## Assessment method
1. Compare configuration against the applicable CIS Benchmark sections.
2. Verify each deviation manually — benchmark tooling output alone is not a finding.
3. Prioritize by exposure (internet-facing first) and exploitability.
4. Record evidence as configuration values only — no real environment data.

## Impact
Increased attack surface, undetected intrusions due to missing logs, and easier lateral movement.

## Remediation
- Apply the CIS Benchmark settings for the platform, with documented exceptions only
- Enable centralized logging / auditing before go-live
- Review firewall / NSG rules for least privilege
- Re-assess on a recurring schedule and after major changes

## Retest
Re-scan after hardening: deviations remediated or formally risk-accepted. **Verified closed for remediated items.**
