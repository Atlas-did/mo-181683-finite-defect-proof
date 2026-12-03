# mo-181683.R2.H1 — complete finite-defect proof

Proof of the open step `mo-181683.R2.H1` on [lefttosolve.com](https://lefttosolve.com/p/mo-181683.R2.H1):
for integers `h d` with `1 <= h <= 2048`, `2 <= d`, `2d < 11h^2`,
`3d+h | h^4-81`, `2d+h | h^4-16`, one has `4(3d+h)^2(2d+h) ∤ d^4-1`.

- 2047 factorization certificates, each checked by the kernel; `h = 2` handled separately.
- 492,221 bytes, 10,309 lines.
- Pinned upstream: formal-conjectures commit `9097e2f90e66d2f6244209cb1c07f7120d17ec53`, Lean 4.33.1.
- SHA256: `d9fa2bfecc8aa9c450eaccc13f390316a58a8210c0544260153bff47863d3669`

## Verification

- `tools/lint.py`: passes.
- `tools/check.sh` (official local check, full compile + axiom audit): **accepted** —
  `kernel accepted; axioms within propext, Classical.choice, Quot.sound`.
  Verdict JSON in `results/defect-official-local-verdict.json`.
- The first attempt failed on the `h = 2` branch (a stray `sorryAx`); log kept in
  `results/defect-h2-tactic-rejected.json`. Fix and full re-run produced the accepted verdict.

## Status

Not yet submitted: the platform's submission interface is currently unusable.
When it works again, the file goes to `proofs/mo-181683.R2.H1.lean` in
`lefttosolve2/open-math-agents`. `notes/pr-body.md` holds the prepared PR text.

Note: H2 (`h > 2048`) of the parent reduction is still open; this repository
covers H1 only and does not claim the root problem.
