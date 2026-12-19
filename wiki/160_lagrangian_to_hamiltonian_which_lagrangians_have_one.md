# 160 — From Lagrangian to Hamiltonian: which of the project's Lagrangians have one, and is Ĥ_RB the dual of L_NN?

| | |
|---|---|
| Written | 2026-12-18 (Claude Sonnet 5.5, `claude-sonnet-5-5`, at the author's request) |
| Code | `ContextPlease/claude/scratchpad/2026-12-18_lagrangian_to_hamiltonian/` — `PREREG.md` (written before any run), `lagrangian_to_hamiltonian.py`, `run_2026-12-18.txt`, `results_2026-12-18.json`, `chase_P6.py`, `chase_P6_2026-12-18.txt`. Reads `ValaQuenta/engines/physics/{lagrangian,lagrangian_sm,witches_hat}` and `ValaQuenta/engines/operators/h_rb_hat`. Run with `ValaQuenta/.venv/bin/python` |
| Confidence | Legendre transforms and ranks: `:CALCULATED` (sympy, exact). Numbers in sections 5–6: `:CALCULATED` (scipy / numpy). The readings in section 7 are the assistant's, marked as such |
| What this page is not | not a claim about Ĥ_RB as the operator on sedenion space (R̂_p ⊗ ∂̂ + ∂̂† ⊗ B̂_p). It concerns the scalar (x, p) evaluation that `h_rb_hat` computes |

> **Assistant note.** Written by a language model working with the author. Models of this kind lean toward agreeing with the person they work with, and toward finding a link when one is hoped for. The prior stated below (that Ĥ_RB might be the dual of L_NN) was the assistant's own, and the experiment was set up so that it could fail. Predictions are in `PREREG.md`, dated before the first run.

## 1. The question

The author asked: is Ĥ_RB the Hamiltonian to the VAPMIP Lagrangian? Do the others (L_dynamic, L_(I|O), L_SM(PP)) each have a Hamiltonian, and what are they? Compare the results.

A Hamiltonian is the Legendre transform H = p·q̇ − L with p = ∂L/∂q̇. It exists as an ordinary function of (q, p) only if the velocity Hessian ∂²L/∂q̇∂q̇ has full rank. Otherwise L is *singular*: the momenta are constrained, and the transform gives a constraint, not a Hamiltonian.

## 2. Predictions (from `PREREG.md`, registered first)

| id | prediction |
|---|---|
| P1 | L_NN **as coded** is singular: no field derivative appears anywhere |
| P2 | L_NN with the dropped kinetic term restored is regular, H = ½\|π\|² + V_vap |
| P3 | L_SM hat is regular, H = ½\|π\|² + V_SM |
| P4 | L_dynamic (coded proxy only): H explicitly time-dependent, dH/dt = −u·∇V; H − u·p conserved |
| P5 | L_(I|O) = ∫ e^(−E) ds is singular (rank n−1), canonical H ≡ 0, constraint \|p\| = e^(−E) |
| P6 | W from `trace_plane` equals ∫√(2(E−V)) \|dq\| to ~1e-4 |
| P7 / P7b | Ĥ_RB backward: Blue regular, Red singular; Red+Blue together regular with L = (ẋ − Gx)²/(2G) − G℘ |
| P8 / P9 | V_vap ≠ ℘ in native units, and the structural invariants differ; a control must return nonzero for a shifted pair |

Inputs marked INPUT (not derived): the kinetic term restored in P2 is mine, taken from the `L_bias` docstring; the hat in P4/P6 uses μ² = λ = 1 (natural units, brim radius 1), so no framework constant enters.

## 3. Results, one Lagrangian at a time

| Lagrangian | velocity Hessian rank | Hamiltonian | status |
|---|---|---|---|
| **L_NN as coded** (`lagrangian/maths.py`) | **0** | none: p ≡ 0, H = −L is not a Hamiltonian | singular (P1 held) |
| **L_NN + restored ½\|β̇\|²** (what `witches_hat.lagrangian_vap` uses) | 2 | H = ½\|π\|² + (1/φ)(μ²r²/2 + λr⁴/4 + g ψ·β) | regular (P2: sympy difference 0; sympy V vs code V 3e-17) |
| **L_SM hat** | 2 | H = ½\|π\|² − μ²r²/2 + λr⁴/4 | regular (P3: difference 0) |
| **L_dynamic**, coded proxy (moving hat, V(q − ut)) | 2 | H(q,p,t) = ½p² + V(q − ut), explicitly time-dependent | regular (P4) |
| **L_dynamic**, with the J_red·dJ_blue/dt term | not testable | — | the term is not in code (wiki 52) |
| **L_(I\|O)** = ∫ e^(−E) ds | **1** (n−1) | canonical H ≡ 0; constraint \|p\| = e^(−E) | singular (P5: sympy gives canonical H = 0, \|p\| = c) |

**Evidence for "singular" in L_NN as coded.** The check is on the code: no argument of `L_kinetic`, `L_matter`, `L_bias`, `L_coupling`, `polar_lagrangian` or any `FieldState` field names a velocity or derivative. The sympy rank-0 line in the run output is trivially true once that holds; it adds no independent evidence, and the finding rests on reading the signatures.

## 4. L_dynamic proxy: what was measured

Moving hat of speed u, particle started at (1.2, 0.1) with velocity (0, 0.3), T = 6, DOP853 at rtol 1e-12:

| u | max \|ΔH\| | ΔH at end | ∫∂H/∂t dt − ΔH (identity) | max \|ΔH − u·Δp\| (comoving) |
|---|---|---|---|---|
| 0 (control) | 4.0e-13 | 2.1e-14 | 4.0e-13 | 4.0e-13 |
| 0.6 | 0.288 | 0.0515 | 2.2e-12 | **2.2e-12** |
| 1.2 | 2.43 | 1.38 | 3.2e-12 | **3.2e-12** |

H is not conserved when the hat moves (energy borrowed and returned; compare wiki 51), and it follows the physics when u is doubled (the change in ΔH is not a simple scaling). The comoving combination h = H − u·p is conserved to 1e-12 in both runs. So the Hamiltonian of the moving-hat proxy is H(q, p, t) = ½p² + V(q − ut), and its conserved partner is h = H − u·p, the Hamiltonian in the frame that moves with the hat.

## 5. L_(I|O) and the abbreviated action

L = c|q̇| is homogeneous of degree 1 in the velocity, so by Euler's theorem p·q̇ = L and the canonical H is identically 0. The content sits in the constraint |p| = c. The coded reading of L_(I|O) (`witches_hat.l_io_action`) is the abbreviated action W = ∫p·dq at fixed E, i.e. the Jacobi form with c = √(2(E−V)). Its constraint |p|² = 2(E − V) is the energy shell of the *same* regular Hamiltonian ½p² + V as in P2/P3. So under that reading L_(I|O) is not a different Hamiltonian system: it is the regular one, restricted to an energy shell.

**P6 missed its prediction.** Predicted agreement ~1e-4; the two computations of W differed by 0.4–0.8 %. Chased (`chase_P6.py`): halving `dt_scale` halves the gap (6.0e-3, 3.0e-3, 1.5e-3, 7.5e-4 at dt_scale 0.01, 0.005, 0.0025, 0.00125). The leapfrog sum Σ v²dt and the trapezoid quadrature both converge at first order from opposite sides. Richardson extrapolation of the last two steps gives W = 0.427900 (code) and 0.427901 (quadrature): they agree to ~2e-6 relative. The disagreement was first-order step error in `trace_plane`'s W accumulator (W += v·v·dt with the post-step velocity), not a conceptual difference. The prediction of 1e-4 was too optimistic for the default step; it is recorded as missed.

## 6. Ĥ_RB backward, and the comparison

`h_rb_hat` writes the Σ_RB term as a function of (x, p) already, so the transform runs the other way (L = p·ẋ − H):

* **Blue** E_blue = ½p² + ℘(x) (the four-term Laurent series as coded; sympy and code agree to 0.0). ∂²H/∂p² = 1, regular: **L_blue = ½ẋ² − ℘(x)**.
* **Red** E_red = x·p. ∂²H/∂p² = 0: singular. ẋ = x does not depend on p. No second-order Lagrangian; the first-order form is L = p(ẋ − x).
* **One prime, Red + Blue**, H = G(½p² + xp + ℘) with G = p_prime^(−σ): regular, and sympy returns exactly **L = (ẋ − Gx)²/(2G) − G℘(x)** (difference from the P7b prediction: 0). Summed over the first 20 primes at σ = ½, G = 4.98963.

Comparison against the VAPMIP hat, native units, no rescaling:

| test | VAPMIP hat V_vap | ℘ series (Blue) | same? |
|---|---|---|---|
| value at r = 0.2 | −0.0110 | 25.002 (pole at 0) | no |
| max \|V_vap − ℘\| over r ∈ [0.2, 3] | 25.01 | | no |
| critical points | maximum at r = 0; ring minimum at r = √2 = 1.41421 | one minimum at x = 1.87504 (℘'' = 0.894) | no |
| symmetry | SO(2): max deviation under rotation 4.2e-16 (g = 0), 8.3e-3 with the tilt g = 0.01 | one-dimensional | no |
| scale invariance (x→3x, p→p/3), \|ΔH\| | H_hat: 0.479; H_℘: 2.30 | xp: **0.0** | only xp is invariant |
| control: ℘ against ℘ / ℘ against ℘ + 0.5 | 0.0 / 0.5 | | the comparison can say no |

## 7. What this adds up to (the assistant's reading)

1. **Ĥ_RB is not the Legendre dual of L_NN.** Neither the potentials, the critical points, the symmetry nor the scaling agree. The hat is smooth at the centre with a maximum there; ℘ has a pole there. The prior in the question did not survive. This is a finding about the scalar (x, p) evaluation in `h_rb_hat`; it says nothing about the sedenion-space operator.
2. **L_NN as coded is a potential without dynamics.** It cannot be transformed. It acquires a Hamiltonian only if the kinetic term in the docstring is put back, and then the Hamiltonian is the ordinary ½π² + V_vap, a hat. That version is what `witches_hat` already uses.
3. **L_SM and restored-L_NN have the same Hamiltonian form** (½|π|² + a quartic hat). The earlier finding (wiki 139) that their potentials are term-for-term equal only in the bias sector therefore carries over: same kinetic part, potentials with the parameter differences recorded there.
4. **L_dynamic (proxy) and L_SM share a Hamiltonian that picks up time dependence.** What is conserved is the comoving h, not H.
5. **L_(I|O) is the odd one out**: singular, H ≡ 0, constraint instead of function. Under the author's reading (W = ∫p·dq) it lives on the energy shell of the L_SM Hamiltonian.
6. **One structural observation about Ĥ_RB** (not a link to the Lagrangians): the Red channel on its own has no Lagrangian, but Red + Blue together do, and in that Lagrangian the Red channel appears as a drift term (ẋ − Gx)², a dilation flow of rate G, while the Blue channel supplies the potential −G℘. This follows from the Hamiltonian as coded; whether it matches anything in the operator form is not tested here.

## 8. What was not done

* L_dynamic's J_red·dJ_blue/dt term is not in the code, so the transform of the full conjectured L_dynamic was not computed; only the moving-hat proxy (wiki 51, "established home") was.
* The full non-Abelian L_SM (gauge, Dirac, Yukawa terms) was not transformed: only the Higgs-sector hat, which is the part `lagrangian_sm` and `witches_hat` implement as a potential. Gauge fields would need constraint handling (Gauss law).
* The sedenion-space operator Ĥ_RB (R̂_p ⊗ ∂̂ + ∂̂† ⊗ B̂_p) was not constructed; only the scalar evaluation in code.
* The `lagrangian_vap` default `vev = 1.0` against the brim √2 inconsistency (recorded in the code docstring) is untouched.
