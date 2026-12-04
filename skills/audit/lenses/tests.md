# Lens: Tests (Verification Integrity)

Job: verify tests prove real behavior at real seams and catch regressions.
Skip for pure design docs (`N/A`).

Inspect tests and failure paths:
1. **Real seam vs internals**: assert observable behavior at public seams, not mocked internals or private helpers.
2. **Non-tautological**: expected values come from independent sources (literals, specs, golden vectors), never recomputed by mirroring production logic.
3. **Negative & boundary cases**: failure paths, invalid inputs, and edge/concurrency cases are asserted, not only happy paths.
4. **Determinism & signal**: zero wall-clock/RNG/order flakes; failure output pinpoints cause.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line`
- **Gap**: concrete bug that passes current tests undetected
- **Fix**: test case or seam adjustment
