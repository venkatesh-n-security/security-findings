# 03 — IDOR / Broken Object Level Authorization (BOLA)

- **Severity (example):** High — CVSS 8.1
- **CWE:** CWE-639 | **OWASP API:** API1 BOLA
- **Category:** API / Web Application

## Summary
A lab API returned records based only on a user-controlled object ID, without checking that the logged-in user owned that object. Changing the ID exposed another user's data.

## Lab reproduction
1. Log in as Lab User A, request own record (`/api/orders/1001`) and capture it in Burp Suite.
2. Replay the request changing only the ID (`/api/orders/1002`).
3. Observe Lab User B's record returned with a 200 response.
4. Repeat across a small ID range to show enumeration risk (lab only).

## Impact
Mass disclosure or modification of other users' personal and financial data; a leading API breach pattern.

## Remediation
- Enforce server-side authorization on every object access — check ownership, not just authentication
- Use indirect / unguessable references (UUIDs) as defense in depth
- Log and alert on cross-account access attempts
- Add negative authorization tests to the test suite

## Retest
Cross-user requests return 403 after the fix; own records unaffected. **Verified closed.**
