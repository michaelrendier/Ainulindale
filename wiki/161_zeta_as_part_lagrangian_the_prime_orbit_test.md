# 161 — Zeta as part Lagrangian: rebuilding the zeros' fluctuation from prime orbits alone

| | |
|---|---|
| Written | 2026-12-18 (Claude Sonnet 5.5, `claude-sonnet-5-5`, at the author's request) |
| Code | `ContextPlease/claude/scratchpad/2026-12-18_zeta_prime_lagrangian/` — `PREREG.md` (registered before the first run, addendum after), `zeta_prime_orbits.py`, `run_2026-12-18.txt`, `results_2026-12-18.json`, `chase_leak_and_null.py` + `chase_2026-12-18.txt`, `chase2_jitter_null_and_blind_lag.py` + `chase2_2026-12-18.txt`. Run with `ValaQuenta/.venv/bin/python` |
| Zeros | CITED, read now: `RiemannHypothesisProof/data/zeros_25000_hp.tsv` (γ₁…γ₂₅₀₀₀, 32 digits, mpmath `siegelz` roots) |
| Confidence | all numbers `:CALCULATED`. The formulas used (Selberg truncation, the prime sum for arg ζ) are from the assistant's memory of the literature and were not re-checked against a source today; the code derives the sign and the 1/m factor from ln ζ = Σ Λ(n)/ln n · n⁻ˢ (the prime sum was derived in the transcript, not copied) |
| What this page is not | not a statement about the Riemann Hypothesis, not a Hilbert–Pólya operator, not a claim that the sum converges on the critical line |

> **Assistant note.** Written by a language model working with the author. The test was set up so the author's picture could fail: predictions were written before the run, the first result looked too good and was chased, and two of the registered predictions missed. The author's reading (primes as closed orbits of action t·ln p) is established mathematics in the Gutzwiller / Berry–Keating / Selberg form; this page is a numerical check of it, not a discovery.

## 1. The question

If ½ is the line where the primes' amplitude p^(−½) sits, and each prime is a closed orbit of period ln p (action t·ln p), can the part of the zeros that is not smooth be rebuilt from primes alone? And is the smooth remainder a separate object, with no primes in it?

## 2. Set-up (independent sides)

* Zeros side (CITED): S_zeros(t) = N_zeros(t) − θ(t)/π − 1, with θ(t) = Im ln Γ(¼ + it/2) − (t/2) ln π. θ comes from the Γ-factor only (checked against `mpmath.siegeltheta`: max difference 1.8e-12).
* Prime side (COMPUTED, sieve to 9·10⁶, 602,489 primes, 603,026 prime powers): S_P(t; x) = −(1/π) Σ w_x(pᵐ) · (1/m) · p^(−m/2) · sin(t · m · ln p), Selberg weight w = 1 for n ≤ x, ln(x²/n)/ln x for x < n ≤ x². No zero enters the prime side; no prime enters the zero side. No scale factor between them.
* Metric R² = 1 − Σ(S_zeros − S_P)² / Σ(S_zeros − mean)² (it can be negative).

## 3. Registered predictions and what happened

| id | prediction | result |
|---|---|---|
| P1 | mean S within ±0.05 of 0; sd within 25 % of √(ln ln T /2π²) = 0.3415 | mean = −1.2e-5 (midpoints), 0.0164 (blind): **held**. sd: **missed as registered** (midpoint sample 0.223, ratio 0.65); on the blind sample sd = 0.4175, ratio 1.22, inside the band |
| P2 | R² rises with x at every step; R²(3000) > 0.5 | midpoint sample: 0.963, 0.984, 0.997, 0.9985, 0.9992, 0.9996 (but leaked, §4). **Blind: 0.557, 0.660, 0.739, 0.789, 0.828, 0.852: held** |
| P3 | Cramér control: \|r\| < 0.15, R² < 0.1 | **missed**: r = 0.56–0.82, R² down to −1.12. The control was flawed (§4); replaced by the jitter null, which meets the same numbers (§5) |
| P4 | lag scan peaks at 0; \|r\| < 0.3·r(0) at ≥ 2 spacings | **held** (midpoints: max \|r\| 0.284; blind: 0.91 at 0, max \|r\| 0.178 at ≥ 2 spacings) |
| P5 | Selberg ≥ sharp cutoff at x = 100…3000 | **held** (midpoints: 0.997/0.963, 0.9985/0.974, 0.9992/0.974, 0.9996/0.952; the sharp cutoff gets *worse* at x = 3000) |
| P6 | r > 0 for x ≥ 30 | **held** |

## 4. The two anomalies, chased

**(a) The first result was too good.** R² = 0.9996 came from evaluating at the midpoints between consecutive zeros. That choice uses the zeros' positions to pick the evaluation points: S there has a spread of 0.22, against 0.42 at random t, so the sample was easier to match. This is an input that leaked (Prime Directive #5). The blind sample (1500 t drawn uniformly in [20, 21900], N(t) counted from the table) gives the numbers that count: **R² 0.56 → 0.85, r 0.75 → 0.92** for x = 10 → 3000. The midpoint numbers stay in `run_2026-12-18.txt` as data.

**(b) The Cramér control shared the answer.** Keeping each integer n with probability 1/ln n keeps 2 with probability 1 (1/ln 2 > 1) and 3 with 0.91. Those carry most of the signal (§6), so r came out at 0.56–0.82. A block shuffle of the primes (8 consecutive primes at a time, 8 seeds) fails the same way: its first block is 2…19, so the dominant frequency set survives (blind R² 0.43–0.78 at x ≤ 1000). Both stay in the record.

## 5. The null that can say no

Jitter every prime's frequency, ln p → ln p + u with u uniform in (−w, w), amplitudes and weights unchanged, 8 seeds, blind sample:

| w | x = 100: R² range / r range | x = 1000: R² range / r range |
|---|---|---|
| 0.0005 | −0.59…−0.45 / 0.016…0.131 | −0.69…−0.55 / 0.031…0.130 |
| 0.005 | −0.66…−0.54 / −0.036…0.053 | −0.81…−0.68 / −0.034…0.041 |
| 0.05 | −0.75…−0.55 / −0.074…0.039 | −0.87…−0.67 / −0.061…0.040 |
| **real primes** | **0.739 / 0.861** | **0.828 / 0.910** |

A frequency error of 5·10⁻⁴ in ln p is enough to destroy the fit (at t ≈ 2·10⁴ it moves the phase by up to 10 rad). The fit needs the exact log-primes.

## 6. Where the fit comes from

Lag scan on the blind sample at x = 1000 (shift of the prime side, in mean zero-spacings): r = 0.91 at 0, 0.25 at ±0.5, 0.11 and 0.08 at ±1, below 0.18 in size from ±2 outward. Fit by t-window (x = 1000): R² = 0.861, 0.811, 0.820, 0.829, 0.816 for t in [20, 4400), …, [17600, 21900): no decay with t.

Nested prime sets (unweighted, all powers to 10⁶, blind sample): primes ≤ 2 give R² 0.19; ≤ 3: 0.30; ≤ 5: 0.38; ≤ 7: 0.42; ≤ 13: 0.47; ≤ 29: 0.54; ≤ 97: 0.62. The first few primes carry most of the variance, consistent with the 1/√p amplitudes.

## 7. Reading (the assistant's)

1. **The oscillating part of the zeros' counting function is reproduced from prime-power orbits, with no zero in the input.** The null fails at every jitter size, so the match depends on the primes' exact logs. The fit does not decay with t. This is the Selberg / Gutzwiller content, checked numerically against 25,000 zeros.
2. **The smooth part is prime-free and sufficient.** θ comes from the Γ-factor alone, and subtracting θ/π + 1 leaves a fluctuation with mean 0.016 (blind) and −1.2e-5 (midpoints): the constant (the 7/8 in N̄) is correct to the sample's resolution. In that sense the "rest" is a separate object, tied to the place at infinity, and the primes are not in it.
3. **The prime sum converges slowly.** At x = 3000 about 15 % of the variance is unexplained. The error terms of Selberg's formula involve the zeros near t, and the sum does not converge absolutely on the line. I did not measure how R² behaves beyond x = 3000, or where the remainder sits.
4. **What this does not show.** It does not show that the zeros are eigenvalues of anything, and says nothing about RH. It is consistent with the author's prime-Lagrangian picture (closed orbits of action t·ln p) but does not single out the primon-gas, xp or Selberg realisation of it.

## 8. Not done

* The primon-gas partition function and its β = it continuation were not computed.
* The residual (the ~15 %) was not decomposed.
* The sharp-cutoff variant was swept only on the midpoint sample.
* The author's phrase "geodesic with a phase offset": the offset found here is θ(t) (Γ-factor), while ½ appears as the amplitude exponent; this is the assistant's reading of the discussion, not a measured result.
