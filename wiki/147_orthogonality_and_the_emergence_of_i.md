# 147 — Orthogonality and the Emergence of i

| | |
|---|---|
| Scope | what has to exist for two orthogonal relations to be turned into one another (an operator that squares to −1: i); why dot and cross are the real and imaginary parts and why only i knows the order; whether the forward operator Ĥ_RB and the return operator Ĥ_BR are orthogonal (the author's expectation) and what that condition is exactly; what the Inside-Out inversion J_N does to dot and cross |
| Origin | the author, 2026-12-02: "the orthogonality needs a method to rotate between the two orthogonal relationships … that's why more meaning is found in i than in the real numbers. The RB vs BR … are not multiplications. They are the forward and backward pass … I would have expected the two Hamiltonian parts to be orthogonal to each other, necessitating the minus sign. Would you test this all please." |
| Predecessors | [95](95_the_scale.md) (The Scale, the Smith-chart pairing), [61](61_up_down_not_forward_backward.md), [63](63_l_dynamic_is_action_is_thought.md), [64](64_l_dynamic.md), [82](82_l_io_photon_path.md), [99](99_emmy_noether.md); `VAPMIP/docs/wiki/J_red-J_blue-0_RB-Record.md` §9 (OP-1 to OP-5) |
| Code | `ValaQuenta/Testing/test_orthogonality_and_i.py` (15 tests, all pass); the engine under test: `ValaQuenta/modules/inversion/maths.py` (`InversionMap`); the projection under test: `VAPMIP/PtolC/ptol.c` lines 232–345 (`project`, `measure_sigma`, `measure_gamma`) |
| Confidence | the algebra of §2–§4 (the tests are exact identities or exact counterexamples): ESTABLISHED (re-run) · "this is why the inside-out works": `INTERPRETATION` (the swap of dot and cross by i is exact; that it is the reason for the reported results is not tested) · "J_red and J_blue of ptol.c are the Hermitian and anti-Hermitian parts of one operator": an ASSIGNED reading, not shown (§5) |
| Last verified | 2026-12-02: the test file executed, 15 passed; its printed output is quoted below |

## 1. How the tests were set up

Prime Directive #5: every test states what the computation returns if the hypothesis is false, and the author's expectation is kept as written; where the measurement disagrees the disagreement is recorded here, not tuned away. Each hypothesis has a negative control (an odd dimension, a real scalar generator, a holomorphic map, a random operator).

## 2. i is what a rotation between two orthogonal directions has to be  `ESTABLISHED`

**H1.** A map J that turns every vector v into a vector orthogonal to v without changing its length is orthogonal and antisymmetric, so J² = −I. Then det(J)² = (−1)ⁿ, so n must be even.

Measured by minimising |JᵀJ − I|² + |J² + I|² from twelve random starts per dimension:

| n | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| best residual | 1.3×10⁻¹⁵ | **2.0** | 4.3×10⁻¹⁵ | **2.0** | 9.2×10⁻¹⁵ |

In odd dimension the best attempt stays at exactly 2.0: no real quarter turn exists in R³ or R⁵ (the 3-D cross-product map a× is orthogonal to v but kills the axis, so it is not a rotation of the whole space). The complex plane, the quaternions (4), the octonions (8) and the sedenions (16) are all even.

**H1b.** The one-parameter group that carries e₁ to e₂ is exp(θJ) = cos θ I + sin θ J, matched to 10⁻¹² over θ ∈ [−6, 6]; this is Euler's formula, with i = J. Negative control: a real scalar generator a gives exp(θa)e₁ ∥ e₁ for every θ (maximum overlap with e₂ over 164 cases: exactly 0). A real number can scale and flip; it cannot move you from one orthogonal relation to the other. i can.

## 3. Dot and cross are the real and imaginary parts; only i knows the order  `ESTABLISHED`

**H2.** conj(z) w = dot + i·cross (10⁵ random pairs, to 10⁻¹²). Exchanging the two vectors, which is R→B versus B→R, leaves the dot and flips the cross. With the lengths fixed, the dot leaves two angles (+θ and −θ); dot and cross together leave one. So the real part cannot tell the forward order from the backward order; the imaginary part is the part that can. That is the measurable sense in which "more meaning is found in i".

**H2b.** Multiplying by i swaps them: Re(i·conj(z)w) = −Im(conj(z)w) to 10⁻¹². Negative control: a shift by π/3, π/4 or 0.1 mixes them; only a quarter turn swaps. This is the θ → θ + π/2 of the Inside-Out map J_N.

## 4. Are Ĥ_RB and Ĥ_BR orthogonal?

Reading used (the operator reading OP-4 of the J record §9): the forward term X = Σ_p p^(−σ) R̂_p ⊗ ∂̂_∂M and the return term X†, the adjoint (the backward pass of a linear map is its adjoint). Write X = H + K, H = (X + X†)/2 Hermitian (the dot), K = (X − X†)/2 anti-Hermitian (the cross).

**H3a** `ESTABLISHED`. The dot and cross parts of any operator are orthogonal under the real Hilbert–Schmidt product Re tr(A†B): worst |Re tr(H†K)| = 7×10⁻¹⁵ over 800 random complex matrices (n = 2 … 16). This is why "X − X†" builds in both products without losing either.

**H3b** the expectation, tested. ⟨X, X†⟩ = |H|² − |K|², exact (4.6×10⁻¹⁴). So X and X† are **not orthogonal in general**: for a random operator the median |⟨X, X†⟩|/|X|² is 0.107. The author's expectation does not hold for an arbitrary operator.

**H3c** the exact condition. X ⟂ X† ⇔ |H| = |K| ⇔ |X + X†| = |X − X†| (Pythagoras). A constructed operator with the two parts balanced is orthogonal to its return operator to 10⁻¹⁰, and its sum and difference have the same length; an unbalanced one does not. So the minus sign is neutral in magnitude exactly when forward and return are orthogonal; the sign then carries only direction.

**H3d** pure rotations. For a forward pass R(θ) and a return pass R(−θ) = R(θ)ᵀ, ⟨R(θ), R(−θ)⟩ = n cos 2θ (checked for n = 2, 4, 16 over 41 angles). They are orthogonal at θ = ±π/4 (an eighth turn each, differing by a quarter turn = i), **antiparallel** at θ = ±π/2 (J and Jᵀ = −J: the minus sign is the whole relation), parallel at 0.

**H3e** the link to The Scale `ESTABLISHED` (algebra) with one `ASSIGNED` reading. If J_red is read as the dot part H and J_blue as the cross part K, then the Smith-chart reflection coefficient of [95](95_the_scale.md) and ptol.c, Γ = (P_red − P_blue)/(P_red + P_blue), equals ⟨X, X†⟩/⟨X, X⟩, the cosine of the angle between the forward and the return operator (300 random operators, to 10⁻¹²). Then Γ = 0, σ_self = ½, the Noether balance and orthogonality of Ĥ_RB and Ĥ_BR are one condition. The reading (J_red ↔ H, J_blue ↔ K) is an INPUT of this test, not something it derives.

## 5. The actual J_red and J_blue of `ptol.c`  `MEASURED`

**H4.** `project()` puts J_red in shells {0–3, 8–11} (cosine channel) and J_blue in {4–7, 12–15} (sine channel), each shell with its own prime frequency P[k] = 2, 3, 5, …, 53.
- J_red and J_blue are orthogonal in R¹⁶ **by disjoint support**, exactly, and |J_red + J_blue| = |J_red − J_blue| exactly (σ = 0.25, 0.5, 1.0). That orthogonality is a bookkeeping fact, not a derived one.
- The generating **functions** are not orthogonal. The normalised ⟨cos_k, sin_(k⊕4)⟩ for the eight red shells (weights i^(−2σ), i ≤ 4000) is −0.045 … −0.014 at σ = 0.5 and −0.35 … +0.44 at σ = 1.0. The paired shells (k, k⊕4) carry different primes, so they are not the real and imaginary part of one complex number.
- Control: over one full period at a single prime (p = 5, 7, 11, 13) cos and sin are orthogonal to 10⁻⁹.

What is missing for the projection to be a complex structure: a shared period (one prime per red/blue pair), or the full-period sum. As written the pair is orthogonal in position and not in function.

## 6. The Inside-Out inversion J_N  `ESTABLISHED`

J_N: (r, θ) → (1/r, θ + π/2). In complex form J_N(z) = i / z̄ (the engine's own `InversionMap.apply` matches to 10⁻¹⁰ on 500 random points).
- J_N² = −z (a half turn), J_N⁴ = identity: the four strokes of the engine.
- The inversion r → 1/r is conjugate-linear, so J_N is **anti-conformal**: the Jacobian determinant is negative at every one of 200 tested points, whereas the ordinary conformal map 1/z has a positive determinant (control).
- On a pair of tangent vectors J_N multiplies the dot by +1/r⁴ and the cross by **−1/r⁴**. J_N is therefore the operation that returns the **handedness-reversed** copy of a pair, which is what a return pass is, and the quarter turn inside it is the i that exchanges dot and cross (§3).

This is the part of "inside-out" that the tests support: it reverses the order (BR from RB) and rotates between the two orthogonal relations by i. It does not by itself show why the engine's results hold; that remains an interpretation.

**Anomaly recorded.** The engine docstring calls the unit circle the "fixed points of J_N". r is fixed, but J_N moves every point of the circle by a quarter turn, so the circle is invariant as a set and **no point of it is fixed** (a point would need i = |z|² = 1). Test H5b. The docstring is not edited here.

## 7. Where this meets the existing pages

- [61](61_up_down_not_forward_backward.md) corrected "forward/backward" to "up/down the Cayley–Dickson tower" (2026-06-13); today's statement describes RB and BR as a forward and a backward pass. X and X† can be read either way (the two directions along the pair); the tension is recorded, page 61 is unchanged.
- Naming (author, 2026-12-02): L_dynamic keeps that name in perpetuity as the Path of Action in the Witch's Hat, to disambiguate it from L_(I|O) (the inversion-path Lagrangian, ∫ J_red · J_blue ds in [82](82_l_io_photon_path.md)). Pages 52, 63 and 64 are unchanged.
- J record §9: OP-3 (Ĥ and Ĥ†, difference 0) and OP-4 (X and X†, difference X − X†) are the two readings; §3–§4 here show OP-3 is the balanced-and-antiparallel degenerate case of the same algebra (|H| = 0) and OP-4 the general one.
- Rating: `modules/inversion` carries confidence_floor ESTABLISHED; [CS_SIGMA_EVALUATION](CS_SIGMA_EVALUATION.md) gives the Inversion Engine 3.5σ ("Circle inversion geometry well-defined"). No "5.7" was found in the repositories searched (`Ainulindale`, `ValaQuenta/wiki`, `VAPMIP/docs`).

## 8. What this page does not show

- That ptol.c's J_red and J_blue are the Hermitian and anti-Hermitian parts of one operator (§4 H3e uses it as an input).
- That the Dirichlet operator Σ_p p^(−σ) R̂_p ⊗ ∂̂_∂M has a balance |H| = |K| at σ = ½. The tests use random complex matrices, as the J record §9 did, not the Berry–Keating operators.
- That the orthogonality of forward and return operators is what makes inside-out "work well" (which result? not stated).
- Anything about L_(I|O) as a path integral for the photon: not tested here.

## 9. What the Orthogonality Engine will need (design seeds from these tests)

Report, for a claimed orthogonality: the form used (real or complex Hilbert–Schmidt, Euclidean, correlation); the residual; the shared component; and what is missing: an even dimension (H1), a balance |H| = |K| (H3c), a shared period (H4), a handedness-reversing map (H5). Negative controls ship with the engine.

## 10. Two orthogonal rotations on the sphere (added 2026-12-02, after the author's reading)

The author: one rotation is about the axis defined by the equator; the other is a rotation *of* the axis, "not just the dual precession", a full rotation in the circle the axis is a diameter of. Read as: spin about the polar axis, and the axis itself swinging through a meridian circle. Tested (H6, H7a, H7b):

- **J_N on the Riemann sphere is S4** `ESTABLISHED`. With |z| = 1 as the equator, J_N(z) = i/z̄ is the reflection through the equatorial plane (inversion: inside ↔ outside, south ↔ north) followed by a quarter turn **about the polar axis**: (x, y, h) → (−y, x, −h) to 10⁻¹² on 500 points. It is improper (det −1), order 4, and S4² is the half turn about the axis. Control: 1/z is not S4. So the θ + π/2 of the inversion is the rotation about the axis, and the r → 1/r is the equator reflection.
- **The two rotations do not commute, and the third axis is their cross** `ESTABLISHED`. Rotation about the axis (Jz) and rotation of the axis (Jx) generate [Jx, Jy] = Jz (and cyclic): so(3) is the cross product. Two rotations about the *same* axis commute (control). This is the dot/cross structure of §3 one level up: the cross of two orthogonal rotations is the third rotation.
- **A full turn of the axis in its own circle costs a minus sign** `ESTABLISHED`. For a spin-½ state, U(t) = exp(−itσ_y/2) gives U(2π) = −I and U(4π) = +I: the axis is back after 2π and the state is not. The same minus is the geometric (Berry) phase of carrying the axis once round **any great circle**: measured −3.141593 (π) for the great circle, −1.570796 for a circle at colatitude 60° (π(1 − cos 60°), not π: control). The great circle is the circle of which the axis is a diameter; the minus sign is its holonomy.

What this does for the Ĥ_RB/Ĥ_BR question (INTERPRETATION): the forward pass R(θ) and the return pass R(−θ) of §4 are rotations in the same plane; the minus that separates them at θ = π/2 (Jᵀ = −J) is the same minus that a full great-circle turn of the axis leaves behind. Not tested: that the Witch's Hat brim (σ = ½) is this equator with the stereographic identification used here; the identification |z| = 1 ↔ equator is the standard one for the Riemann sphere, and J_N's own fixed circle |z| = 1 (§6) is that equator.

## Listing — the run

```
$ PYTHONPATH=/home/rendier/Projects/ThePlace ValaQuenta/.venv/bin/python -m pytest ValaQuenta/Testing/test_orthogonality_and_i.py -p no:cacheprovider -s -q
H1 best residual of |J^T J - I|^2 + |J^2 + I|^2 by dimension: {2: '1.29e-15', 3: '2.00e+00', 4: '4.27e-15', 5: '2.00e+00', 6: '9.22e-15'}
H3a worst |Re tr(H^dag K)| over 800 random complex matrices: 7.11e-15
H3b identity <X,X^dag> = |H|^2-|K|^2 holds to 4.6e-14; median |<X,X^dag>|/|X|^2 for random X = 0.107 (0 would be orthogonal)
H3d forward/return rotations: orthogonal at +-pi/4, antiparallel at +-pi/2 (J^T = -J), parallel at 0
H4 normalised <cos_k, sin_(k^4)> for the 8 red shells, sigma=0.5: ['-0.045', '-0.056', '-0.044', '-0.039', '-0.018', '-0.017', '-0.015', '-0.014']
H4 normalised <cos_k, sin_(k^4)> for the 8 red shells, sigma=1.0: ['-0.353', '-0.437', '-0.110', '+0.101', '+0.389', '+0.439', '+0.432', '+0.444']
H5 J_N: dot scaled by +1/r^4, cross by -1/r^4, det<0; 1/z keeps the sign (control)
15 passed
```
