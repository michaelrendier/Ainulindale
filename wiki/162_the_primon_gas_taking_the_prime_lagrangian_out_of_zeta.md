# 162 — The primon gas: taking the prime Lagrangian out of ζ, and what is left

| | |
|---|---|
| Written | 2026-12-18 (Claude Sonnet 5.5, `claude-sonnet-5-5`, at the author's request) |
| Code | `ContextPlease/claude/scratchpad/2026-12-18_primon_gas/` — `PREREG.md` (registered before the first run; addendum registered before the chase), `primon_gas.py`, `run_2026-12-18.txt`, `results_2026-12-18.json`, `chase_wall_and_zeros.py`, `chase_2026-12-18.txt`, `chase_results_2026-12-18.json`. Run with `ValaQuenta/.venv/bin/python` |
| Zeros | CITED, read now: `RiemannHypothesisProof/data/zeros_25000_hp.tsv` |
| Confidence | all numbers `:CALCULATED`. The primon gas (Julia 1990, Spector 1990) and the explicit formula for π(x) are used from the assistant's memory of the literature and were not re-checked against a source today |
| What this page is not | not a statement about RH; the zero-point energy is dropped (INPUT) and the fermionic variant ζ(β)/ζ(2β) is not treated |

> **Assistant note.** Written by a language model working with the author. This is the experiment the author asked to see ("the one my brain wants to see"). Two of the registered predictions missed, the miss was chased with a prediction registered first, and the chase held; a regularisation step in section 5 is flagged for the author to rule on.

## 1. The model

One oscillator per prime: L_p = ½q̇² − ½ω_p²q², ω_p = ln p, ħ = 1. The velocity Hessian has rank 1 (regular), so (as in wiki 160) H_p = ½π² + ½ω_p²q², checked with sympy. States are natural numbers n = Π pⁿᵖ with energy ln n. With the zero-point energy dropped (INPUT; Σ ½ ln p diverges), Z(β) = Tr e^(−βH) = Π (1 − p^(−β))⁻¹ = Σ n^(−β) = ζ(β). The physical region is Re β > 1; β = 1 is the Hagedorn wall (the pole of ζ).

Independent sides: the gas side is a sum over primes ≤ 10⁷ (664,579 primes, sieve); the ζ side is mpmath's own ζ, which does not use the Euler product. The per-oscillator geometric series in the run output is an identity, not a test.

## 2. Registered predictions and results

| id | prediction | result |
|---|---|---|
| Q1 | tail error P^(1−β)/((β−1) ln P) in ln Z, P = 10⁷ | β = 2: 5.9e-9 (≤ 5e-8) **held**; β = 1.5: 3.5e-5 vs 3.9e-5 **held**; β = 1.1: 0.085 vs 0.098 **held**; β = 1.01: 1.40 (> 1, not converged) **held** |
| Q2 | mean energy U_P(β) = Σ ln p/(p^β − 1) against −ζ'/ζ | β = 2: 1.0000e-7 (tail estimate 1e-7) **held**; β = 1.5: 6.32e-4 (tail estimate 6.32e-4) **held** |
| Q3 | jitter each ln p by U(−0.05, 0.05): error ≥ 1000× worse | 8 seeds, error 0.011–0.037 against 5.9e-9, at least 1.9·10⁶× worse **held** |
| Q4 | at β = ½ + iγₙ, \|Z_P\| stays > 10⁻³ and decreases with P | median \|Z_P\| over 20 zeros: 0.204, 0.139, 0.110, 0.083, 0.083, **0.201** at P = 10², 10³, 10⁴, 10⁵, 10⁶, 10⁷; min 7.5e-4 and **max 27,965** at 10⁷. The first half held (against \|ζ\| ≈ 10⁻¹⁴ or below there); the "decreases" half **missed** |
| Q5 | at midpoints, median \|Z_P/ζ − 1\| decreases with P and is < 0.25 at 10⁷ | 0.248, 0.204, 0.259, 0.550, 1.33, **4.90** at 10²…10⁷ (max 613). **Missed** |
| Q6 | `geometric_coupling(p, σ)` = e^(−σ ω_p) | an identity by algebra (max difference 5.6e-17); **not evidence**, flagged as a tautology |

For σ > 1 the gas *is* ζ: errors follow the tail law and the mean energy equals −ζ'/ζ (that is Σ Λ(n) n^(−β), prime powers only). On the critical line the gas gets *worse* as primes are added.

## 3. The chase: the Hagedorn wall

At σ = ½ the partial sum Σ_{p≤P} p^(−s) has no limit: from π(x) ~ li(x) it grows like P^(1−s)/((1−s) ln P), about √P/ln P in size. At P = 10⁷ that is ~200 divided by |1−s|, which is up to 14 at t = 14.1: the observed e^(10.2) = 27,965 is that wall term. The explicit formula (from memory) gives, for D = ln|Z_P/ζ|:

D(P, s) ≈ Re Ei((½ − it)L) − Σₙ [Ci(|γₙ − t|L) + Ci((γₙ + t)L)],   L = ln P.

The first term is the wall; the sum is over the cited zeros (both conjugates). Registered before the run (addendum in `PREREG.md`): C1 the wall term alone correlates with D at r > 0.9; C2 adding the zero sum lowers the RMS residual by a factor ≥ 2; C3 zeros with their heights jittered by ±0.4 local spacings must not.

Ten midpoints between the first eleven zeros, 40 values of P from 10³ to 10⁷:

| t | r(D, wall) | rms \|D\| | rms(D − wall) | rms(D − wall + zeros) | factor | best jittered-zero factor (8 seeds) |
|---|---|---|---|---|---|---|
| 17.58 | 1.000 | 2.77 | 0.045 | 0.005 | 8.6 | 0.81 |
| 23.02 | 0.999 | 2.16 | 0.073 | 0.005 | 13.3 | 1.01 |
| 27.72 | 0.999 | 1.51 | 0.053 | 0.009 | 5.7 | 0.79 |
| 31.68 | 0.998 | 1.70 | 0.103 | 0.004 | 22.9 | 0.94 |
| 35.26 | 0.999 | 1.37 | 0.065 | 0.007 | 8.8 | 1.28 |
| 39.25 | 0.998 | 1.62 | 0.093 | 0.007 | 14.2 | 1.28 |
| 42.12 | 0.995 | 1.09 | 0.113 | 0.009 | 12.5 | 1.07 |
| 45.67 | 0.998 | 1.13 | 0.069 | 0.006 | 11.5 | 1.14 |
| 48.89 | 0.990 | 1.01 | 0.145 | 0.007 | 21.3 | 1.61 |
| 51.37 | 0.996 | 1.05 | 0.102 | 0.007 | 14.3 | 0.99 |

C1 held (r ≥ 0.99), C2 held (factors 5.7–22.9, all ≥ 2), C3 held (best control factor 1.61 < 2). The zero sum takes the residual from ~0.05–0.15 down to ~0.005–0.009, against a signal of rms 1–2.8 in D.

## 4. Reading (the assistant's)

1. **The prime Lagrangian is a complete description of ζ for σ > 1, and only there.** It reproduces ζ and −ζ'/ζ to the tail law and fails exactly where the Euler product stops converging. The zeros are not in the gas: at the zeros the partial product does not go to zero, and past 10⁶ primes it grows.
2. **What the gas does on the critical line is a divergence with a known form.** The excess is Ei((1−s)L): the Hagedorn wall, set by π(x) ~ li(x), carrying no information about the zeros.
3. **The rest is the zeros, and it enters as log singularities.** Once the wall is removed, what remains of D is the sum of Ci(|γₙ − t|L) terms, one per zero, each singular at t = γₙ; the 25,000 cited zeros account for the residual to 0.005–0.009, and zeros displaced by a fraction of a spacing do not. So the part of ζ that lies beyond the gas (the continuation) is, term by term, the zero spectrum. It is its own object in the sense that nothing in the gas's Lagrangian produces it; it is "a consequence of the primes" only through the explicit-formula duality (wiki 161): the zeros fix the primes' fluctuation and the primes fix the zeros.
4. **A reading, not a result**, of the earlier question: Ĥ_RB's per-prime weight p^(−σ) is e^(−σ ln p), the Boltzmann factor of one quantum of prime p at β = σ (Q6; an identity). The sum over primes with those weights is the prime zeta function P(σ), and ln ζ = Σₖ P(kσ)/k. Whether Σ_RB was built from that is not tested.

## 5. For the author to rule on

Removing the wall term is a **subtraction of a divergent piece**. It has no free parameter (the term comes from π(x) ~ li(x) and the position σ = ½; nothing is fitted), and it is the same thing as analytic continuation of the prime zeta function. Prime Directive #1 is about fitted constants, which this is not; the author should say whether a derived subtraction of this kind counts as renormalisation for this project. Until then it is used only inside the chase, to explain the miss, and not to build any claim.

## 6. Not done

* The fermionic gas Π(1 + p^(−β)) = ζ(β)/ζ(2β) (squarefree numbers) and the zero-point regularisation.
* The explicit formula's k ≥ 2 and lower-order terms were left out of the right-hand side; the residual of 0.005–0.009 is their size at most, but they were not computed.
* Midpoints only (first 10 of them); a blind sample in t, as in wiki 161, was not drawn here.
* The case t = γₙ exactly: D diverges (ζ = 0), which is the Ci singularity; not evaluated.
