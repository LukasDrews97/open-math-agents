# A177356 finite core (n <= 54, b = 2, all seeds z0 <= n) â€” proved

Target: `OMA.R_oeis_a177356_R1_H1_R1.H1` (the finite side of the split in
[lefttosolve2 PR #227007](https://github.com/lefttosolve2/open-math-agents/pull/227007),
reduction of step `oeis-a177356.R1.H1` of A177356).

`R1_H1_R1_H1_fincore.lean` is the submission file (rename to
`proofs/oeis-a177356.R1.H1.R1.H1.lean`). Verified with `tools/check.sh`
on the pinned formal-conjectures 9097e2f, Lean 4.33.1:
`accepted; axioms within propext, Classical.choice, Quot.sound`
(actual: propext, Quot.sound), lean phase 31 s, file 116 KB.

Method: for all 1485 pairs (n, z0) with 1 <= n <= 54, 1 <= z0 <= n,
the first-zero index was computed (max 12176, attained at (54,13) and
(54,27); 0 is absorbing, so the first-zero witness is exact).
Proof: `interval_cases n; interval_cases z0;`
`exact (m, by omega, by set_option maxRecDepth 3000000 in decide)`.

Prerequisite: reductions/oeis-a177356.R1.H1.R1.lean (PR #227007, author
@bobcy2015) must be merged to upstream main first â€” submitting a proof of
its step before the reduction lands is rejected for good (filed-early).
