# Firoozbakht’s Conjecture — Version 2

![Research](https://img.shields.io/badge/Research-Analytic%20Number%20Theory-blue)
![Lean](https://img.shields.io/badge/Lean-4.19.0-purple)
![Mathlib](https://img.shields.io/badge/Mathlib-v4.19.0-blue)
![Theorems](https://img.shields.io/badge/Formal%20Declarations-2295-success)
![Certificates](https://img.shields.io/badge/Exact%20Certificates-951-success)
![Verification](https://img.shields.io/badge/Independent%20Rational%20Audit-Passed-brightgreen)
![Version](https://img.shields.io/badge/Version-2-orange)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24857124.svg)](https://doi.org/10.5281/zenodo.24857124)

## Publication

**Firoozbakht’s Conjecture: A Conditional Global Verification Criterion for Prime Gaps up to 2106 and Certified Two-Sided Reduction through 4000**

```math
p_{n+1}^{1/(n+1)}\lt p_n^{1/n}
```

### Seventeen Research Stages and Final Reproducibility Audit

- **Author:** Farhad Banazadeh
- **Affiliation:** Independent Researcher
- **Version:** V2
- **Publication date:** December 5, 2026
- **Field:** Analytic and Computational Number Theory
- **Formal verification:** Lean 4 and Mathlib
- **Zenodo DOI:** [10.5281/zenodo.24857124](https://doi.org/10.5281/zenodo.24857124)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)

---

## 1. Research Overview

This publication presents a substantial extension of the author's previous investigation of Firoozbakht’s conjecture.

The research develops explicit analytic criteria, rigorous rational certificates, two-sided prime-gap localization, formal mathematical proofs, and independently reproducible numerical verification.

The cumulative investigation consists of seventeen research stages followed by a comprehensive final reproducibility audit.

Its principal contributions are:

- Extension of the conditional global prime-gap criterion from 2072 to 2106.
- Exact conditional reduction of global validity through gap 4000.
- Certification of 947 paired failure and safety endpoints.
- Four additional certified examples for larger isolated gaps.
- Formal mathematical verification using Lean 4.
- Independent verification of all final endpoint certificates using exact rational arithmetic.
- Unconditional formal certification of three consecutive-prime boundary pairs.
- Preservation of the complete chronological research and computational record.

## 2. Firoozbakht’s Conjecture

Let p_n denote the n-th prime number.

Firoozbakht’s conjecture asserts that

```math
p_{n+1}^{1/(n+1)}\lt p_n^{1/n}
```

for every positive integer n.

Equivalently, the sequence

```math
p_n^{1/n}
```

is strictly decreasing.

The conjecture may also be expressed in the exact integer-power form

```math
p_n^{n+1}\gt p_{n+1}^{n}.
```

The unrestricted conjecture remains open.

## 3. Exact Mathematical Reformulation

Let p and q be consecutive primes, and define

```math
p=p_n,\qquad q=p_{n+1}=p+g,
```

```math
g=q-p,\qquad n=\pi(p),\qquad L=\log p.
```

The conjectured inequality is equivalent to

```math
\pi(p)\log\left(1+\frac{g}{p}\right)\lt\log p.
```

Consequently,

```math
g\lt p\left(\exp\left(\frac{\log p}{\pi(p)}\right)-1\right).
```

These equivalences provide the mathematical foundation for the analytic and formal investigations.

## 4. Global Prime-Gap Formulation

Write F(p,q) for Firoozbakht’s inequality at consecutive primes p and q.

Define G(M) to mean that Firoozbakht’s inequality holds for every consecutive-prime pair whose gap is at most M.

```math
G(M):
\quad
q-p\leq M\Longrightarrow F(p,q).
```

The quantification is over all consecutive-prime pairs, without an upper restriction on the starting prime.

The corresponding Lean definitions are:

- `FiroozbakhtAt`
- `GlobalUpTo`

These definitions use Mathlib's natural-number primality and prime-counting functions.

## 5. Prime-Counting Upper-Bound Criterion

Suppose a positive upper bound U(p) satisfies

```math
\pi(p)\leq U(p).
```

A sufficient condition for Firoozbakht’s inequality is

```math
g\lt p\left(\exp\left(\frac{\log p}{U(p)}\right)-1\right).
```

A simpler sufficient condition is

```math
g\leq\frac{p\log p}{U(p)}.
```

If the prime-counting upper bound has the form

```math
U(p)=\frac{pA(L)}{L},
```

the sufficient criterion becomes

```math
g\leq\frac{L^2}{A(L)}.
```

The publication develops and formally verifies several explicit versions of these criteria.

## 6. Principal Global Result: Prime Gaps Through 2106

Under the explicitly stated analytic and computational premises, the publication establishes

```math
\boxed{G(2106)}.
```

Thus Firoozbakht’s inequality holds for every consecutive-prime pair satisfying

```math
q-p\leq2106,
```

irrespective of the magnitude of its starting prime.

The principal external inputs are:

1. Axler's explicit upper estimate for the prime-counting function.
2. Previously published verification below 2^64.
3. The reported exhaustive prime-gap coverage with gap cap 1854 through the stated frontier.

The result also establishes validity for every consecutive-prime pair starting below

```math
X=1.445\times10^{20},
```

under the same premises.

The exact frontier is

```text
144500000000000000000
```

The final formal result is independent of the Fiori–Kadiri–Swidinsky estimates.

## 7. Progress Beyond Version 1

| Research result | Version 1 | Version 2 |
| --- | ---: | ---: |
| Conditional global gap criterion | 2072 | 2106 |
| Reported coverage frontier | 10^20 | 1.445 × 10^20 |
| Two-sided reduction through 4000 | — | Established conditionally |
| Final continuous endpoint pairs | — | 947 |
| Additional isolated endpoint pairs | — | 4 |
| Formal theorem declarations | 34 in the retained baseline | 2295 |
| Final reproducibility audit | — | Completed |

Version 1 is preserved as a separate scholarly record:

[https://doi.org/10.5281/zenodo.24368695](https://doi.org/10.5281/zenodo.24368695)

Version 2 retains the historical research stages while strengthening and extending their mathematical conclusions.

## 8. Two-Sided Prime-Gap Localization

For each specified gap g, the research constructs two exact integer endpoints:

```math
Y_g\lt U_g.
```

These endpoints divide the starting-prime domain into three regions.

| Region | Conditional mathematical conclusion |
| --- | --- |
| Failure zone [X, Y_g] | Any consecutive-prime pair of exact gap g would violate the conjecture |
| Residual strip (Y_g, U_g) | Direct verification is still required |
| Safety zone [U_g, infinity) | Firoozbakht’s inequality holds analytically |

The failure-zone statement is a conditional implication about hypothetical prime pairs.

It does not assert that a counterexample has been discovered.

## 9. Exact Conditional Reduction Through 4000

The final continuous certificate family covers every even gap

```math
g=2108,2110,2112,\ldots,4000.
```

There are exactly

```math
\frac{4000-2108}{2}+1=947
```

gap sizes in this family.

Under the stated external analytic and coverage assumptions, the publication proves that G(4000) is equivalent to the following finite requirements for every one of these gap sizes:

1. No consecutive-prime pair of exact gap g begins in the failure zone.
2. Every consecutive-prime pair of exact gap g beginning in the residual strip satisfies Firoozbakht’s inequality.

The infinite safety tail is handled analytically.

The entire logical reduction is formally checked in Lean.

The remaining exact-gap exclusions and residual-strip searches have not yet been performed.

Therefore, the 4000 result is a formally established conditional equivalence, not a completed global verification through 4000.

## 10. Direct Prime-Counting Envelope

The research constructs a two-sided prime-counting envelope from the explicit estimates of Fiori, Kadiri and Swidinsky.

Define

```math
A(L)=\sum_{k=0}^{10}\frac{k!}{L^k}.
```

For a suitable certified error parameter E, the resulting bound takes the form

```math
\frac{x}{\log x}(A(L)-E)
\leq\pi(x)\leq
\frac{x}{\log x}(A(L)+E).
```

The construction uses exact differentiation, inverse-logarithmic expansions, outward-rounded rational logarithm intervals, and a certified base anchoring argument.

The analytic estimates and the supplied base prime count remain explicit hypotheses.

## 11. Strict Rational Logarithm Bounds

A central improvement is the use of the strict rational inequalities

```math
\frac{2t}{2+t}
\lt
\log(1+t)
\lt
\frac{t(2+t)}{2(1+t)},
\qquad t\gt0.
```

Define

```math
M(p,g)=p\log\left(1+\frac{g}{p}\right)
```

and

```math
T(p)=\frac{p\log p}{\pi(p)}.
```

Firoozbakht’s inequality is then equivalent to

```math
M(p,g)\lt T(p).
```

The rational lower and upper bounds are

```math
M_-(p,g)=\frac{2pg}{2p+g},
```

```math
M_+(p,g)=\frac{g(2p+g)}{2(p+g)}.
```

They satisfy

```math
M_-(p,g)\lt M(p,g)\lt M_+(p,g).
```

Their exact difference is

```math
M_+(p,g)-M_-(p,g)
=
\frac{g^3}{2(p+g)(2p+g)}.
```

These inequalities and the supporting monotonicity arguments are formally verified in Lean.

## 12. Variable-Error Certificates

The research employs gap-dependent analytic error parameters to sharpen both failure and safety endpoints.

The Stage 15 error overhead is

```math
E=e+2.4\times10^{-10}.
```

For the later logarithmic domain, Stage 16 improves this to

```math
E=e+6\times10^{-12}.
```

This represents a fortyfold reduction of the additive overhead.

The improved bounds produce narrower certified residual strips.

Floating-point root calculations are used only to propose candidate endpoints. Acceptance of those endpoints depends on exact rational certification and formal Lean proofs.

## 13. Selected Final Certified Endpoints

The following are selected rows from the final continuous certificate family.

| Gap g | Failure endpoint Y_g | Safety endpoint U_g |
| ---: | ---: | ---: |
| 2108 | 145593448761995000000 | 145593498013437000000 |
| 2200 | 392169076644875000000 | 392169164432526000000 |
| 2300 | 1124984062148629000000 | 1124984230341455000000 |
| 2500 | 8661279672611752000000 | 8661280274501796000000 |
| 3000 | 1022409042804690163000000 | 1022409062488904414000000 |
| 3500 | 82251196238040267471000000 | 82251196357902765258000000 |
| 4000 | 4884352231415412295600000000 | 4884352234709103869750000000 |

All 947 final continuous endpoint pairs are included in the publication and accompanying research materials.

## 14. Aggregate Residual-Strip Reduction

For the complete continuous family of 947 gap sizes, the aggregate residual-strip width is

```text
233980687740277000000
```

The aggregate width of the original remaining domains is

```text
306530048472672600252318000000
```

The corresponding aggregate width ratio is approximately

**0.00000007633205583143232%.**

This ratio measures the relative width of the residual strips.

It is not:

- A percentage of completed prime-gap verification.
- A probability of a counterexample.
- A percentage of primes already checked.
- A certificate that the failure zones are free of the specified gaps.

Interval overlaps are counted separately for each gap.

## 15. Additional Isolated Large-Gap Certificates

Beyond the continuous family through 4000, the publication establishes four additional paired endpoint certificates.

| Isolated gap | Approximate failure endpoint | Approximate safety endpoint |
| ---: | ---: | ---: |
| 5000 | 8.51884765718761 × 10^30 | 8.51884766334536 × 10^30 |
| 10000 | 4.46043746971838 × 10^43 | 4.46043747371162 × 10^43 |
| 100000 | 3.58084883630522 × 10^137 | 3.58084884510985 × 10^137 |
| 180000 | 2.97395627482231 × 10^184 | 2.97395628453604 × 10^184 |

The exact integer endpoints are preserved in the supplementary source and numerical data.

Each pair is formally certified in Lean and independently checked using rational arithmetic.

These are isolated examples, not continuous verification through gap 180000.

## 16. Analytic Safety for Arbitrary Fixed Gaps

The final analytic framework also establishes sufficient safety conditions for arbitrary fixed gap bounds.

Under the specified analytic hypotheses, for a starting prime p at or above the stated frontier, the condition

```math
g\leq\frac{1}{2}(\log p)^2
```

implies Firoozbakht’s inequality.

Consequently, for any positive fixed gap bound G, a sufficient analytic safety threshold is

```math
p\geq\max\left(X,\exp(\sqrt{2G})\right),
\qquad g\leq G.
```

This gives an infinite analytic safety tail for every fixed gap bound.

It does not establish the unrestricted conjecture for arbitrary variable prime gaps.

---

## 17. Formal Mathematical Verification in Lean 4

A central contribution of this publication is its extensive machine-checked mathematical development.

| Formal verification component | Result |
| --- | ---: |
| Lean version | 4.19.0 |
| Mathlib version | v4.19.0 |
| Named theorem declarations | 2295 |
| Final continuous endpoint pairs | 947 |
| Additional isolated endpoint pairs | 4 |
| Total final paired certificates | 951 |
| Recursive primality proofs | 64 |
| Cumulative project source modules | 117 |
| Independent final audit module | 1 |
| Total rebuilt modules | 118 |
| New axiom declarations | 0 |
| Proof placeholders | 0 |

The formal development covers algebraic identities, analytic inequalities, monotonicity arguments, rational bounds, primality certificates, endpoint certificates, and the precise global reduction theorems.

External analytic and computational assumptions are represented explicitly as theorem arguments.

They are not introduced as new axioms.

The declaration count includes supporting lemmas and certificates, rather than 2295 separate research discoveries.

## 18. Principal Lean Theorems

Selected named results from the formal development include:

| Lean declaration | Mathematical role |
| --- | --- |
| `global_gap_2106_axler_only` | Global gap criterion through 2106 without FKS |
| `global_gap_2106_without_FKS` | Alternative formal 2106 criterion |
| `pi13_bracket` | Two-sided prime-counting envelope |
| `Li13_bracket` | Anchored logarithmic-integral bounds |
| `uniform_log_safety14` | Uniform analytic safety |
| `safe_zone_MU14` | Rational safety criterion |
| `global3000_iff15` | Refined exact reduction through 3000 |
| `all_certificates15` | Aggregate certification of the Stage 15 family |
| `all_certificates16` | Aggregate certification of the Stage 16 family |
| `pi16_bracket` | Refined Stage 16 prime-counting envelope |
| `T16_bracket` | Refined threshold bounds |
| `global4000_iff16` | Exact conditional reduction through 4000 |
| `axlerTail_of_published_bound17` | Transfer from Axler's published estimate |
| `global2106_closed17` | Final global 2106 criterion |
| `all_pairs_below1445_closed17` | Validity below the stated frontier |
| `global4000_closed17` | Final conditional 4000 reduction |

The supplementary theorem inventory records all 2295 declarations, together with their source modules and line numbers.

## 19. Formal Certification of Boundary Primes

Three coverage boundaries require special treatment because a consecutive-prime pair may cross an exhaustive computational frontier.

The publication provides formal certificates establishing the primality and consecutiveness of all three boundary pairs.

| Component | Count |
| --- | ---: |
| Certified consecutive-prime boundary pairs | 3 |
| Principal prime endpoints | 6 |
| Recursive primality proofs | 64 |
| Intermediate composite integers certified | 349 |

The primality proofs use recursive Lucas certificates and Mathlib's `lucas_primality` theorem.

Every intervening integer is independently certified composite using a supplied proper divisor.

The boundary-pair results are unconditional.

Their correctness does not depend on the reported exhaustive prime-gap coverage.

## 20. Independent Exact-Arithmetic Verification

All 951 final endpoint pairs were independently replayed using Python exact rational arithmetic.

This numerical verification is methodologically separate from both the floating-point candidate generators and the Lean certificate arithmetic.

The independent audit uses the logarithm expansion

```math
z=\frac{r-1}{r+1},
\qquad 1\leq r\leq2.
```

```math
\log r=
2\sum_{k=0}^{N-1}
\frac{z^{2k+1}}{2k+1}+R_N.
```

The remainder satisfies

```math
0\leq R_N\leq
\frac{2z^{2N+1}}{(2N+1)(1-z^2)}.
```

The independent audit uses N = 24.

Its reported results are:

| Verification component | Result |
| --- | --- |
| Final endpoint pairs | 951/951 passed |
| Rational logarithm enclosures | 1902/1902 passed |
| Endpoint ordering | Passed |
| Domain conditions | Passed |
| Bridge inequalities | Passed |
| Error coefficients | Passed |
| Failure-bound comparisons | Passed |
| Safety-bound comparisons | Passed |
| Uniform safety conditions | Passed |

The independent replay requires only the Python standard library.

No floating-point approximation is accepted as the final certificate.

## 21. Research Development: Seventeen Cumulative Stages

| Stage | New declarations | Cumulative total | Principal contribution |
| --- | ---: | ---: | --- |
| Baseline | 34 | 34 | Original 2072 formalization |
| 1 | 29 | 63 | Differential and polynomial audit |
| 2 | 28 | 91 | Reconstruction of Axler's upper-bound tail |
| 3 | 22 | 113 | Thirteen certified root brackets |
| 4 | 39 | 152 | Improved thresholds and 2110 windows |
| 5 | 74 | 226 | Refined inverse-logarithmic bounds |
| 6 | 24 | 250 | Degree-28 primitive and Chebyshev errors |
| 7 | 134 | 384 | Parametric error bounds and 2300 windows |
| 8 | 94 | 478 | 189 unified windows |
| 9 | 23 | 501 | Reported coverage and global 2106 criterion |
| 10 | 19 | 520 | Removal of FKS from the 2106 result |
| 11 | 112 | 632 | 97 two-sided zones |
| 12 | 485 | 1117 | 447 paired endpoint certificates |
| 13 | 21 | 1138 | Direct FKS prime-counting envelope |
| 14 | 21 | 1159 | Strict rational logarithm inequalities |
| 15 | 499 | 1658 | 447 refined paired endpoint certificates |
| 16 | 559 | 2217 | Extension through 4000 and four isolated examples |
| 17 | 78 | 2295 | Independent audit and boundary formalization |
| 18 | 0 | 2295 | Final clean rebuild and reproducibility audit |

The complete chronological research record is retained, including intermediate results subsequently strengthened or superseded by later stages.

## 22. Final Reproducibility Audit

Stage 18 constitutes the final independent reproducibility audit of the cumulative formal project.

All 117 project source modules were rebuilt in a fresh project-specific object directory, followed by the separate `Stage18Audit` module.

The audit examined all 2295 indexed theorem roots using Lean's own `CollectAxioms` algorithm.

Only the following standard foundational axioms were reported:

- `propext`
- `Quot.sound`
- `Classical.choice`

No additional axiom declarations, proof placeholders, or final build failures were reported.

The independent rational certificates and manuscript-table checks were also replayed from the release source.

## 23. Reproducible Formal Environment

The archived formal environment targets:

- Lean 4.19.0
- Mathlib v4.19.0
- Python 3
- mpmath for candidate generation only

The pinned Mathlib commit is

```text
c44e0c8ee63ca166450922a373c7409c5d26b00b
```

From the extracted `lean/` directory, the documented reproduction commands are:

```bash
lake update
lake exe cache get
lake build
lake env lean Stage18Audit.lean
python3 boundary_certificates.py
python3 audit_stage17.py
```

The authoritative research archive includes the original source, exact numerical data, audit scripts, theorem inventory, and verification logs.

Previously compiled project proof objects are not required for the clean rebuild.

---

## 24. Mathematical and Computational Research Status

| Result | Status |
| --- | --- |
| Exact mathematical reformulations | Formally verified |
| Analytic implications under stated premises | Formally verified |
| Conditional global criterion through 2106 | Formally verified |
| Exact conditional reduction through 4000 | Formally verified |
| All 951 final paired endpoint certificates | Formally verified |
| Independent rational numerical replay | Passed |
| Three consecutive-prime boundary pairs | Unconditionally verified in Lean |
| Clean formal rebuild and axiom audit | Completed |
| Independent exhaustive verification of the external coverage frontier | Not performed |
| Remaining failure-zone exclusions | Not performed |
| Remaining residual-strip prime-gap checks | Not performed |
| Unrestricted Firoozbakht conjecture | Open |

The distinction between formal mathematical verification, independent certificate verification, and exhaustive prime-gap enumeration is fundamental to the interpretation of this research.

## 25. Research Materials

The publication and accompanying research archive preserve:

- The complete Version 2 manuscript.
- LaTeX source materials.
- The Lean 4 formal development.
- All 2295 indexed theorem declarations.
- Exact integer endpoint tables.
- Rational certificate generators.
- Independent Python verification scripts.
- Recursive primality certificates.
- Computational CSV files.
- Complete verification and rebuild logs.
- External assumption and source ledgers.
- Historical research-stage packages.
- Version 1 research materials.
- Technical supplementary documentation.

These materials support transparent inspection, independent mathematical review, and long-term computational reproducibility.

The official published research archive is available through Zenodo.

## 26. Publication and Version History

### Version 1 — November 19, 2026

Conditional global verification criterion for prime gaps through 2072.

[https://doi.org/10.5281/zenodo.24368695](https://doi.org/10.5281/zenodo.24368695)

### Version 2 — December 5, 2026

Conditional global verification criterion through 2106, certified two-sided reduction through 4000, complete final endpoint certification, and comprehensive formal reproducibility audit.

[https://doi.org/10.5281/zenodo.24857124](https://doi.org/10.5281/zenodo.24857124)

The versions constitute successive stages of the same research programme.

## 27. Citation

Banazadeh, Farhad (2026). *Firoozbakht’s Conjecture: A Conditional Global Verification Criterion for Prime Gaps up to 2106 and Certified Two-Sided Reduction through 4000 — Seventeen Research Stages and Final Reproducibility Audit*. Version 2. Zenodo.

DOI: [10.5281/zenodo.24857124](https://doi.org/10.5281/zenodo.24857124)

### BibTeX

```bibtex
@misc{Banazadeh2026FiroozbakhtV2,
  author = {Banazadeh, Farhad},
  title = {Firoozbakht's Conjecture:
           A Conditional Global Verification Criterion
           for Prime Gaps up to 2106 and
           Certified Two-Sided Reduction through 4000},
  year = {2026},
  month = {December},
  publisher = {Zenodo},
  version = {2},
  doi = {10.5281/zenodo.24857124},
  url = {https://doi.org/10.5281/zenodo.24857124}
}
```

## 28. Researcher Profiles

- **Author:** Farhad Banazadeh
- **ORCID:** https://orcid.org/0009-0004-7023-0298
- **GitHub:** https://github.com/FarhadBanazadeh
- **DataCite Commons:** https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- **OEIS:** https://oeis.org/wiki/User:Farhad_Banazadeh

## 29. Keywords

Firoozbakht’s conjecture, prime numbers, prime gaps, analytic number theory, computational number theory, prime-counting function, explicit inequalities, formal mathematics, Lean 4, Mathlib, theorem proving, Lucas primality certificates, exact rational arithmetic, logarithmic inequalities, certified numerical computation, reproducibility.

---

**Research, formalization, and computational implementation by Farhad Banazadeh.**

**December 2026 — Version 2**

**Machine-checked mathematical proofs • Independently verified exact certificates • Reproducible research**
