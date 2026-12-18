# 159 · The Hamiltonian reading: Hamiltonian LLMs, HAMMER, and the window

**2026-12-17.** Measurements: `VAPMIP/Currentwork/EulerTop/RESULTS_2026-12-17.md`, `VAPMIP/Currentwork/Hammer/RESULTS_2026-12-17.md`; record: `VAPMIP/docs/wiki/J_red-J_blue-0_RB-Record.md` §10–11. Predictions were written before every run (`PREREG*.md`). Papers: ZIP-0418 and the Worring blog (company draft, claims unverified), arXiv:2509.25240 (read in full, PDF local only); wiki 158 lists the citations.

## Two different Hamiltonians
*Hamiltonian LLMs* use the Hamiltonian of mechanics: a conserved function H(q, p) generating a symplectic flow. *HAMMER* uses a Hamiltonian PATH: a graph tour that visits every node once. Both carry Hamilton's name and have nothing else in common. This project needs both, for different jobs: the flow (state evolution on the window) and the path (which slot comes next).

## How the window works (`PtolC/ptol.c`, the child's voice)
* The window is `ring[16]`: `ring[0]` the anchor, `ring[1..15]` the last fifteen content words, newest at `ring[1]` (`cv_place`); `t` increments once per word placed, whether read from the speaker or written. The state labelling over the same sixteen slots (wiki 44): e0 anchor, e1..e7 dark poles, e8 cursor, e9..e15 light poles; a dark and its light pole are XOR 8 apart.
* The Guide Path is the frame, a list of slot types: `DET N V DET N` (SVO), `DET N V PREP DET N` (SVP), `DET N AUX ADJ` (SVA). For each slot `cv_pick` builds candidates (the prompt's lemmas at weight 1, plus the top-12 co-occurrence neighbours at 0.6), weights each by P(word | previous)^(coherence·(1 + g)) × the candidate weight, boosts the speaker's own words, prunes below a floor (GABA), narrows or widens the pool (NE, GLU) and takes the rank the novelty knob names (DA). P and −log₂ P are recorded: a sentence is a path with a bit cost.
* Closed-class slots (DET, PREP, AUX, CONJ) are picked from small lists by the same bigram. Connectives between sentences (`CV_CONN`: throughline, elaborate, wrap, reverse) are NOT picked: they rotate in a fixed order (the Python picks at random). That is the open gap in the "15 edges" picture: the edges are not yet probabilistic.
* The forward pass is the pick, slot by slot. The repass is twofold: `mh_ear_user_turn` re-reads the speaker's turn and corrects the state, and `cv_revisit` re-picks a content slot under the antagonist tone when the margin is thin (turbulent, three or more candidates within half of the best) and keeps the sharper pick.

## The Hamiltonian LLM example, in outline (ZIP-0418)
1. Split the hidden state into (q, p). 2. Each layer is a leapfrog step: half-kick p ← p − (dt/2)V′(q), drift q ← q + dt·p, half-kick. 3. Attention enters as an added force Attn(q). 4. Stack the layers: the whole network is a composition of symplectic maps. 5. Claimed consequences: bounded energy (stable training), exact invertibility (provenance), summable commuting Hamiltonians (composition), tolerance of low precision. As written the leapfrog listing omits the attention force it defines.

## HAMMER, in outline (arXiv:2509.25240)
Embed every training sample (mean-pooled backbone states); form the cosine-similarity matrix M; order the samples by a minimum-cumulative-similarity Hamiltonian path (adjacent samples as unlike as possible), found by an η-greedy heuristic with random restarts (exact is NP-hard); train the RL run in that order instead of shuffled. Claimed: early diversity avoids local optima, +3 to +4% on maths benchmarks.

## Side by side
| | Hamiltonian LLM | HAMMER | This project |
|---|---|---|---|
| "Hamiltonian" means | H(q, p), symplectic flow | graph tour visiting each node once | both: Ĥ_RB and the Euler top (flow); the Guide Path over window slots (tour) |
| What it orders or evolves | hidden states through depth | training samples | words through a 16-slot window |
| Conserved / optimised | energy | cumulative adjacent similarity (minimised) | |Ĵ|² (top); bits −log₂ P (the path cost) |
| Direction | forward and exactly invertible | one order, fixed in advance | forward pass and repass; ANS encodes last-to-first |
| What carries order | the dynamics | an offline sort | the ring and the frame |
| Learner it acts on | SGD-trained network | SGD-trained policy | additive counts (usage store, bigram): order-blind |

## Conclusions (each measured; see the results files)
1. **The gear flow is dissipative, not Hamiltonian** (volume change Π(1 + g·d2_k)); the Euler top with a splitting integrator is the Hamiltonian realisation of the three faces (|J|² and volume exact). Leapfrog and Strang splitting are the same family.
2. **Volume preservation is not the Hamiltonian property.** A leapfrog layer with a non-gradient force still has det 1 and is exactly invertible, but is not symplectic and has no conserved energy (defect 0.55, energy +600 in the toy). The HLLM claims need the attention force to be a gradient; the ZIP does not show it.
3. **Phase 17's det(L_a) = 1 holds only on the orthogonal directions** (basis and non-zero-divisor pairs); generic unit sedenions contract (mean det 0.21). L_e8 is a complex structure compatible with the (q, p) = (e_k, e_{k+8}) pairing, so the doubling gives the phase-space structure; a conserving layer on the whole window needs the splitting construction. Phase 1's Gnarl map is area preserving only in its sequential form.
4. **HAMMER's paper is internally inconsistent** (Example 3's path sums to 0, not −0.5; Algorithm 1 as printed keeps the most similar path) **and its mechanism fails in a model**: a minimum adjacent-similarity path alternates between the two least-similar classes (82% of the first 50 picks), covers fewer classes than random (even on long-tailed data, 6 of 30 against 16.5), and trains worse (AUC 0.54 against 0.82). Its diversity score can rate that prefix HIGHER. A coverage-first order works (+0.04). Real gains on LLM reinforcement learning are not tested here.
5. **Order cannot matter to an additive-count learner** (exactly, in the model), so HAMMER has no purchase on the Monad's usage store or bigram; it could matter only for the SGD-trained parts (the ridge meter).
6. **Sentence order sits just above random in lexical similarity** (adjacent cosine 0.236 against 0.206; HAMMER's minimum order 0.072, the maximum 0.376). A Guide Path should aim at a band near the corpus value, not at a minimum.

## Hamiltonian fields, as a proposal to test (not a result)
A Hamiltonian field is the vector field X_H = Ω∇H a scalar H generates on phase space; its flow keeps H and phase volume. A field theory puts H on a lattice: sites with (q_i, p_i) and bond terms between neighbours. The window is such a lattice: 16 sites (content words) on a path graph with 15 bonds (the connectives), so H = Σ sites [p²/2 + V(q)] + Σ bonds W(q_i, q_{i+1}). Leapfrog is a forward pass with a repass in one step (half-kick, drift, half-kick). Cumulative bits −log₂ P along a path is a discrete action; the Dijkstra word path of wiki 44 is its extremal, and the discrete Legendre transform of such an action is the symplectic structure (discrete variational mechanics; the literature is not checked here). The ANS integer is a lossless, invertible record of the trajectory: replay instead of lookup. Open: define V and W from counted quantities with no fitted parameter; test whether the window's own update, with the bond term, is symplectic.

## Open
The graph for the Guide Path nodes (the 16 window slots with an edge where the product is not a zero divisor, or each kite's six assessors with the octahedron edges); probabilistic connectives; whether the repass is the second half-kick; a Tuning-the-Engine Phase 50 page for this (not written: the author's call).
