# 02 — Cross-Site Scripting (XSS)

- **Severity (example):** Medium — CVSS 6.1
- **CWE:** CWE-79 | **OWASP:** A03 Injection
- **Category:** Web Application

## Summary
User input in a lab application was reflected / stored and rendered in the browser without proper output encoding, allowing JavaScript execution in a victim's session context.

## Lab reproduction
1. Submit a unique marker string into a comment / search field.
2. Confirm the marker is returned unencoded in the page source.
3. Submit a lab proof payload (e.g. `<script>alert(document.domain)</script>` or an event-handler variant) in the lab app.
4. Observe execution when the page is viewed.

## Impact
Session hijacking, credential theft via fake forms, defacement, and actions performed as the victim user.

## Remediation
- Context-aware output encoding on every render
- Use a vetted templating framework with auto-escaping enabled
- Add a restrictive Content-Security-Policy header
- Validate input, but treat encoding as the primary control

## Retest
Payloads render as inert text after the fix; CSP header present. **Verified closed.**
