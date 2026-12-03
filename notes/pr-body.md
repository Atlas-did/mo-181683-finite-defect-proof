Proves the complete finite-defect step `mo-181683.R2.H1`: for every integer `1 ≤ h ≤ 2048`, no gap `d` satisfying the step's bounds and divisor filters passes the quartic divisibility test. This does not address the unbounded-defect step H2 or claim a solution of the root conjecture.

The proof supplies prime-power factorizations of `|h^4 - 16|` for the 2047 values `h ≠ 2`. A general divisor-completeness lemma shows that every possible `2*d+h` occurs in the enumerated list. Each factorization, its prime factors, and the exclusion test are checked by Lean. The exceptional value `h=2` is handled by `interval_cases` on `2 ≤ d ≤ 21`.

All helpers and certificates are included in the single proof file. No statement or reduction is changed. The generator is not trusted by the proof; ordinary `decide` checks the finite tests, and `native_decide` is not used.

Validation:

- `python -I tools/lint.py proofs/mo-181683.R2.H1.lean data/catalog.json`: passes; file size 492,221 bytes.
- Local `tools/check.sh` against formal-conjectures commit `9097e2f90e66d2f6244209cb1c07f7120d17ec53` (Lean 4.33.1): `accepted`, exit code 0.
- Final `OMA.solution` axiom audit: exactly `propext`, `Classical.choice`, `Quot.sound`; no `sorryAx`.

The official GitHub `check-proof` result is still required for platform acceptance.
