# Lens: Security (Trust Boundaries, Auth, Privacy)

Job: find injection, auth bypasses, trust-boundary gaps, and PII/secret leaks.
If there is no untrusted input, external boundary, auth, or secrets/PII, reply `N/A` and stop.

Trace untrusted inputs and access paths:
1. **Injection & validation**: SQL/command/path/template injection, unvalidated payloads at API/CLI/DB boundaries, exposure scope (`127.0.0.1` vs `0.0.0.0`).
2. **Auth & access control**: missing or bypassable authN/authZ, IDOR/cross-tenant access, privilege escalation, unsafe session/CSRF/SSRF handling.
3. **Secrets & privacy**: credentials, tokens, or PII written to logs, errors, diffs, or unredacted traces.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line` (or section)
- **Exploit**: concrete payload or access path → impact
- **Fix**: boundary check, access guard, or redaction
