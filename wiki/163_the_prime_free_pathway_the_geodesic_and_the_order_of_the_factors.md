# 163 — The prime-free pathway: the clean geodesic, the continuous factor flow, and the order in which the factors fall

| | |
|---|---|
| Written | 2026-12-18 (Claude Sonnet 5.5, `claude-sonnet-5-5`, at the author's request) |
| Code | `RiemannHypothesisProof/rhp/primefree.py` + `tests/test_primefree.py` (7 pass); experiments in `ContextPlease/claude/scratchpad/2026-12-18_continuous_pathway/` — `PREREG.md` (Addenda A before run 1, B and C around the chase), `run_continuous_pathway.py`, `run_2026-12-18.txt`, `chase.py`, `chase_2026-12-18.txt`, JSON results |
| Zeros | CITED, read now: `RiemannHypothesisProof/data/zeros_1_to_3600.csv` (3066 zeros, mpmath siegelz polished) |
| Confidence | all numbers `:CALCULATED`. Riemann–Siegel C0, the Buchstab boundary term, Gram's law, and the prime geodesic theorem (Huber, Selberg) are used from the assistant's memory and were not re-checked against a source today; C0 is checked against mpmath's siegelz in the run |
| What this page is not | not a statement about RH; not one continuous curve through all factors: that object was not built |

> **Assistant note.** Written by a language model working with the author. The author stated the answer he expects (a prime-free pathway exists); the code was written to the definitions in the PREREG, and each test says what a false answer returns. Four registered predictions missed; each was chased with a prediction registered first.

## 1. What "prime geodesic" is in the author's own files
`CONTEXT_PRIMER_2026-07-31_TWO_TREES_FERMAT_ZETA_L_IO` and `.clauderc_ValaQuenta` (slot correspondence, 2026-08-04): **L = x**, the pole term of ψ(x), is the clean geodesic ("the path of least primes"); **ψ_Cheb = x − Σ_ρ x^ρ/ρ** is the bent path L_(I|O); the **zero sum** is the counterpart of the Fermat potential; factoring is de-lensing. `.clauderc_canonical_maths` (2026-08-22): with origin 1 = e₀ and destination N pinned, a factor pair is a geodesic node symmetric about √N (d ↔ N/d; definitional). The standard sense of the phrase (a primitive closed geodesic of a hyperbolic surface, Selberg zeta over them) is a third reading, from memory only.

## 2. Two spaces, one split
| | clean geodesic (no prime) | bend | where the primes appear |
|---|---|---|---|
| x (primes' domain) | L(x) = x | −Σ_ρ x^ρ/ρ (zeros only) | the staircase ψ(x) = L + bend |
| t (zeros' domain) | θ(t): ζ(½+it) = e^{−iθ}Z, χ(½+it) = e^{−2iθ}, N̄ = θ/π + 1 | integers n ≤ √(t/2π) with phase t ln n | S(t) (wiki 161) |

## 3. Measured (run_2026-12-18.txt, chase_2026-12-18.txt)
* **t-space, no sieve.** The n = 1 term alone (Gram) puts exactly one zero in every one of 118 Gram intervals below t = 270; the first failures are k = 125 (g = 280.8) and 126. Z(t) from the integers with C0 matches 1.000 of the 119 zeros below 270 with 2 spurious sign changes (rms against mpmath siegelz 0.0014); without C0, 0.983. Random phases per integer: mean 0.494, max 0.756 over 64 seeds.
* **x-space.** L = x plus the zero sum against the staircase ψ(x) at 400 blind real x ∈ [10⁴,10⁶]: r = 0.9931 (K = 3066), 0.757 (K = 10); zeros jittered by ±0.4 spacing: |r| ≤ 0.13.
* **Order of the factors.** Integers do not fall one at a time: they fall in groups, one group per prime, at τ = ln p. n vs ln spf correlates 0.012, n vs ln gpf 0.204 (paper: 0.008, 0.22). The prime-free flow (Buchstab ω) gives the group sizes: registered formula (x/p)ω(u)/ln p MISSED (fraction 0.58; worse than flow-blind; 196 predicted where 2 is counted at p = 1409). Post-hoc with the boundary term −p: 0.941 within 1.5/ln p; RMS ln(g/g̃) 0.125 against 0.963 flow-blind; +14 % residual at p ≈ 300–1300 remains.
* **Off-line scaling.** D_P = ln Z_P − [Ei((1−s)ln P) − Ei((1−s)ln 2)], 200 blind t: median |D_P − D_ref| falls with log-slope −0.081, −0.184, −0.352, −0.513 at σ = 0.5, 0.6, 0.75, 0.9 (registered bands around ½−σ = 0, −0.1, −0.25, −0.4, all held). Two decades of P, σ ≥ ½ only.
* **Wall = flow exponent.** E₁(−x) = −Ei(x) − iπ (definitional): the flow's e^{±E₁} and the wall's Ei are one function. Σ_{p>y} −ln(1−p^{−s}) against E₁((s−1)ln y): relative gap ≤ 1.1 % at every cell; the registered sign and −½ slope MISSED (difference of two near-equal terms, chased).

## 4. Reading
The primes enter in two places only: the scale marks where the flow is read, and the staircase from which L = x is subtracted. Everything else in this page runs without a prime list. The integers' arithmetic still enters through the phases t ln n (ln n = Σ ln p_i): the null shows the phases matter. The geodesic alone is right until the n ≥ 2 wheels outweigh the n = 1 term (t ≈ 281).
Open: one continuous curve through all factors (P2/P5/Zipper of the paper §11.5–11.6); the off-line side σ < ½; why the boundary term, not the leading term, is what the order needs.
