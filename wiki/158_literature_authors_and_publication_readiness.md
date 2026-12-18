# 158 · Literature, the authors cited, and publication readiness

**2026-12-17.** Source of record for who is cited, where it is used, and how each repository stands against the Journal of Open Source Software's spec. Machine-readable twins: `ValaQuenta/CITATION.cff`, `ContextPlease/claude/references/INDEX.md`, `~/.clauderc_citations`, `~/.clauderc_licenses` (`@LIC_JOSS_SPEC`). Earlier citation work: wiki 98, 101, 118, 128.

## Why this page exists

A free Gemini deep-research report on the ThePlace folder (read from `/home/rendier/Desktop/SpaceGemini/theplace_literature_and_novelty_audit_explorer.html`) could not read the repositories and says so. It is a generic map of calculator-engineering literature. Its bibliographic entries were checked against Crossref and arXiv on 2026-12-17 and are correct; its prose about this code is nil; "no public match for H_hat_RB" says nothing about the mathematics, since the name is ours. The author's instruction: keep everything up to JOSS spec, even though the whole thing is "a notepad of information"; releases must carry licensing.

## Authors and works, by use in this project

| Authors | Work | Used in | Status |
|---|---|---|---|
| Meurer, Smith, Paprocki, Čertík, Kirpichev, Rocklin et al. | SymPy: symbolic computing in Python, PeerJ CS 3:e103 (2017), doi 10.7717/peerj-cs.103 | 33 ValaQuenta files, 11 VAPMIP, 5 FourthAgePapers | built against; in `CITATION.cff` |
| Bailey, Borwein | Experimental mathematics: examples, methods and implications, Notices AMS 52(5) 502-514 (2005) | `mp.pslq` in `h_rb_hat/irrational_constants.py` and its test | built against; local copy of the preprint only |
| Harris et al.; Virtanen et al. | NumPy, Nature 585:357-362 (2020), doi 10.1038/s41586-020-2649-2; SciPy 1.0, Nature Methods 17:261-272 (2020), doi 10.1038/s41592-019-0686-2 | everywhere | built against; in `CITATION.cff` |
| Johansson et al. | mpmath 1.3.0 (software) | zeros and constants: 31 ValaQuenta files, 17 VAPMIP, 45 RiemannHypothesisProof | built against |
| de Moura, Ullrich | The Lean 4 theorem prover and programming language, CADE-28 (2021), doi 10.1007/978-3-030-79876-5_37 | LeanScratch | built against |
| Goldberg | What every computer scientist should know about floating-point arithmetic, ACM Computing Surveys 23(1):5-48 (1991) | the tolerances of tests and gallery self-checks | queued |
| Brent, Zimmermann | Modern Computer Arithmetic (2010), arXiv:1004.4710 | constants engines | queued |
| Fousse, Hanrot, Lefèvre, Pélissier, Zimmermann | MPFR, ACM TOMS 33(2):13 (2007) | reached only through optional gmpy2 | queued |
| Johansson | Arb, IEEE Trans. Computers 66(8):1281-1292 (2017), arXiv:1611.02831 | none (mpmath's author) | queued |
| Panchekha, Sanchez-Stern, Wilcox, Tatlock | Herbie, PLDI 2015; with Damouche, Martel, Qiu: FPBench, LNCS (2017) | candidate tools for the closed forms | queued |
| Sibidanov, Zimmermann, Glondu | The CORE-MATH project, ARITH 2022 | none | queued, low relevance |
| Yang, Li, Ma, Shi, Du, Cheng, Zheng | HAMMER: Hamiltonian curiosity augmented LLM reinforcement, arXiv:2509.25240 (2025) | the Guide Path as a node path (VAPMIP) | read in full; PDF local only |
| Zoo Labs / Worring; Lu et al. | Hamiltonian LLMs (ZIP-0418 draft, blog); MixT, arXiv:2605.25344 | the Euler-top discussion | queued; company draft, claims unverified; abstract only |
| OEIS Foundation; LMFDB Collaboration | the databases | uniqueness checks | tools; NOT yet run on any object of ours |

Library licences (read from installed metadata): `ValaQuenta/NOTICE`. The CARMA preprint of Bailey-Borwein and the HAMMER PDF stay local: no redistribution right.

## JOSS spec, per repository (2026-12-17, `tools/joss_check.py`)

Gates read at joss.readthedocs.io: OSI licence file; more than six months of public history; tests and CI; README with installation; CONTRIBUTING; tagged releases or a changelog; AI-use disclosure; demonstrated research impact (not checkable from files; none exists: 0 stars, 0 forks).

| Repository | Status | Still failing |
|---|---|---|
| ValaQuenta | passes every file-based gate | research impact; no tag (a changelog stands in) |
| GenerationalLineage | passes except history | five months of history; reaches six on 2027-01-17 |
| RiemannHypothesisProof | CI | no workflow |
| Ainulindale, FourthAgePapers, SedenionSpectralRelativity, TuringStack, UniversalSynth, ArdaQuenta, PtolemyDesktop, SemanticWordEngine | tests, CI | not software with a test suite (several are documents) |
| ContextPlease, ZorkMapper, AbrikosovTree, BulletCluster, Ptolemy2, RedPages | history, tests, CI (RedPages also README installation) | public less than six months |
| MultiplicationMatrixExplorer | history, CI | public less than six months |
| DeriveCancerDrugs, MedicineIsAlwaysFree | tests, CI, README installation | |
| VAPMIP, POE | not eligible as licensed | proprietary licence |
| PTorrent | not scaffolded | GPL root against LGPL core, open item |
| AISensoryServer, TeleGraviScope | no licence file | the author's default is GPL v3; contents unchecked, so nothing was added |

The scaffold wrote `CITATION.cff`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `AI_USE.md` and, where missing, `CHANGELOG.md` into every GPL repository above (GenerationalLineage: changelog and AI_USE only). Every `AI_USE.md` leaves the author's attestation blank on purpose.

**Releases.** A tag must carry `LICENSE`, `NOTICE`, `CITATION.cff` (its version equal to the tag), `CHANGELOG` and `AI_USE.md`, and so must the built archive: `tools/joss_check.py REPO --release TAG` and `ValaQuenta/.github/workflows/release.yml`, with `MANIFEST.in`. Cutting a tag is the author's decision.

## Open

1. **Visibility.** The author says VAPMIP and POE are private for now; GitHub shows both public (created 2026-05-11 and 2026-05-30). Only the author can change it (repository settings). VAPMIP's history up to this date is public and stays so in any copy already taken.
2. 203 of 222 ValaQuenta engine source files carry no per-file licence notice (GenerationalLineage enforces one by test). The GPL recommends, does not require. Author's call.
3. The AI-use attestation, in every repository.
4. Uniqueness checks of our own objects (OEIS, LMFDB, PSLQ): none run.
5. `irrational_constants.py` states irrationality statuses "from memory" (aca_lint L1); nothing in the report verifies them.
