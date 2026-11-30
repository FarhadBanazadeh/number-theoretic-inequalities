# A Global Verification Criterion for Firoozbakht’s Conjecture for Prime Gaps up to 2072

## Explicit Prime-Counting Bounds and Computational Data up to 10²⁰

---

## 1. Research Metadata

| Field | Information |
|---|---|
| Author | Farhad Banazadeh |
| Research area | Number Theory |
| Subject | Prime Numbers and Number-Theoretic Inequalities |
| Version | V1 |
| Date | 19 November 2026 |
| DOI | 10.5281/zenodo.24368695 |
| Publication platform | Zenodo |
| Research type | Analytical and Computational Number Theory |
| ORCID | 0009-0004-7023-0298 |

**Original research publication:**

https://doi.org/10.5281/zenodo.24368695

---

## 2. Research Overview

This research develops a global sufficient criterion for Firoozbakht’s conjecture by combining explicit analytical upper bounds for the prime-counting function with published computational prime-gap data.

The principal result establishes that every consecutive-prime gap of size at most 2072 satisfies Firoozbakht’s inequality, regardless of the magnitude of the starting prime, conditional on the precisely stated computational coverage assumptions.

The analytical framework incorporates:

- Explicit prime-counting inequalities of Dusart.
- Inverse-logarithmic expansions of Axler.
- Axler’s 2024 rational upper bound.
- Exact logarithmic reformulations.
- Monotone sufficient prime-gap thresholds.
- Counterexample exclusion criteria.
- Published verification below 2⁶⁴.
- Reported exhaustive prime-gap analysis through 10²⁰.
- A general verified-range transfer principle.
- Arithmetic reproducibility and boundary-coverage analysis.
- Prospective extensions to larger even prime gaps.

The work does not claim a proof of the unrestricted Firoozbakht conjecture or an independent exhaustive prime-gap computation.

---

## 3. Firoozbakht’s Conjecture

Let

$$
p_1,p_2,p_3,\ldots
$$

denote the increasing sequence of prime numbers.

Firoozbakht’s conjecture, attributed to the Iranian mathematician Farideh Firoozbakht, asserts that the sequence

$$
p_n^{1/n}
$$

is strictly decreasing.

Equivalently,

$$
p_{n+1}^{1/(n+1)} \lt p_n^{1/n}
$$

for every positive integer n.

An equivalent integer-power formulation is

$$
\boxed{p_{n+1}^{n} \lt p_n^{n+1}}
$$

The unrestricted conjecture remains open.

---

## 4. Notation and Prime-Gap Definitions

Throughout this research, write

$$
p=p_n
$$

$$
q=p_{n+1}=p+g
$$

$$
g=p_{n+1}-p_n
$$

$$
L=\log p
$$

and

$$
n=\pi(p).
$$

Here:

- p is the starting prime.
- q is the next consecutive prime.
- g is the consecutive-prime gap.
- π(x) is the prime-counting function.
- log denotes the natural logarithm.

Except for the initial pair (2, 3), every consecutive-prime gap is even.

---

## 5. Exact Logarithmic Reformulation

Taking logarithms of Firoozbakht’s inequality gives

$$
(n+1)\log p \gt n\log(p+g).
$$

Rearranging,

$$
\boxed{\pi(p)\log\left(1+\frac{g}{p}\right)\lt\log p}
$$

This is equivalent to the exact gap inequality

$$
\boxed{
g\lt p\left(
\exp\left(\frac{\log p}{\pi(p)}\right)-1
\right)
}
$$

The strict inequality is essential.

Equality in the exact exponential threshold would not establish Firoozbakht’s inequality.

---

## 6. General Prime-Counting Upper-Bound Criterion

Suppose a positive function U satisfies

$$
\pi(p)\leq U(p).
$$

Then either of the following conditions is sufficient for Firoozbakht’s inequality.

### Exponential criterion

$$
g\lt p\left(
\exp\left(\frac{L}{U(p)}\right)-1
\right).
$$

### Linear criterion

$$
\boxed{g\leq\frac{pL}{U(p)}}
$$

The linear criterion follows from the strict elementary inequality

$$
\log(1+t)\lt t,\qquad t\gt0.
$$

Consequently,

$$
\pi(p)\log\left(1+\frac{g}{p}\right)
\lt
\frac{\pi(p)g}{p}
\leq
\frac{U(p)g}{p}
\leq L.
$$

Thus even a weak inequality in the sufficient linear threshold produces the strict inequality required by Firoozbakht’s conjecture.

---

## 7. Two General Forms of the Criterion

If an explicit upper bound has the form

$$
U(p)=\frac{pA(L)}{L},
$$

then a sufficient condition is

$$
\boxed{g\leq\frac{L^2}{A(L)}}
$$

Alternatively, if

$$
U(p)=\frac{p}{B(L)}
$$

with a positive denominator, then

$$
\boxed{g\leq LB(L)}
$$

is sufficient.

These two formulations provide a general mechanism for transferring explicit prime-counting estimates into prime-gap inequalities.

---

## 8. Explicit Prime-Counting Bounds of Dusart

Three published upper bounds considered in the manuscript are

$$
\pi(x)\leq
\frac{x}{\log x}
\left(1+\frac{1.2762}{\log x}\right),
\qquad x\gt1,
$$

$$
\pi(x)\leq
\frac{x}{\log x-1.1},
\qquad x\geq60184,
$$

and

$$
\pi(x)\leq
\frac{x}{\log x}
\left(
1+\frac{1}{\log x}
+\frac{2.334}{(\log x)^2}
\right),
$$

for

$$
x\geq2953652287.
$$

Their corresponding sufficient prime-gap thresholds are

$$
D_1(L)=\frac{L^2}{1+1.2762/L},
$$

$$
D_2(L)=L^2-1.1L,
$$

and

$$
D_3(L)=
\frac{L^2}{1+1/L+2.334/L^2}.
$$

Each estimate must be applied within its established validity range.

The exploratory expression

$$
L^2-4L
$$

is also discussed in the manuscript but is not used as an established global theorem.

---

## 9. Historical Eight-Term Inverse-Logarithmic Expansion

For historical and numerical comparison, the manuscript considers an earlier expansion of the form

$$
\pi(x)\lt\frac{x}{L}A_{\mathrm{old}}(L),
$$

where

$$
\begin{aligned}
A_{\mathrm{old}}(L)
={}&1+\frac1L+\frac2{L^2}
+\frac{6.35}{L^3}\\
&+\frac{24.35}{L^4}
+\frac{121.75}{L^5}\\
&+\frac{730.5}{L^6}
+\frac{6801.4}{L^7}.
\end{aligned}
$$

Within an independently established validity range, the corresponding sufficient threshold would be

$$
g\leq\frac{L^2}{A_{\mathrm{old}}(L)}.
$$

This expression is retained for comparison only.

Its precise historical attribution and validity threshold require separate confirmation and are not needed for the principal theorem.

---

## 10. Axler’s Improved Seventh-Inverse-Power Bound

Axler’s 2024 Proposition 5 provides an explicit upper bound of the form

$$
\pi(x)\lt\frac{x}{L}A_7(L),
$$

where

$$
\begin{aligned}
A_7(L)
={}&1+\frac1L+\frac2{L^2}
+\frac{6.024334}{L^3}\\
&+\frac{24.024334}{L^4}
+\frac{120.12167}{L^5}\\
&+\frac{720.73002}{L^6}
+\frac{6098}{L^7}.
\end{aligned}
$$

The stated validity range is

$$
x\gt1.
$$

The resulting sufficient prime-gap threshold is

$$
\boxed{H_7(L)=\frac{L^2}{A_7(L)}}
$$

and hence

$$
g\leq H_7(L)
$$

implies Firoozbakht’s inequality.

The bracket contains inverse powers through the seventh power, corresponding to a final term of order

$$
\frac{x}{(\log x)^8}.
$$

A formal asymptotic expansion with factorial coefficients cannot replace an explicit inequality without a justified error estimate.

---

## 11. Axler’s 2024 Rational Prime-Counting Estimate

The decisive analytical input is Theorem 2 of Axler’s 2024 paper:

$$
\pi(x)\lt\frac{x}{B(\log x)},
\qquad x\geq48,
$$

where

$$
\begin{aligned}
B(L)
={}&L-1-\frac1L
-\frac{3.024334}{L^2}\\
&-\frac{12.975666}{L^3}
-\frac{71.048668}{L^4}\\
&-\frac{461.364417856444}{L^5}
-\frac{4331.1}{L^6}.
\end{aligned}
$$

The denominator is positive throughout the range

$$
L\geq64\log2.
$$

This rational estimate supplies the principal analytical threshold used in the global gap-size theorem.

---

## 12. The Main Sufficient Gap Threshold

Define

$$
F(L)=LB(L).
$$

Explicitly,

$$
\begin{aligned}
F(L)
={}&L^2-L-1
-\frac{3.024334}{L}\\
&-\frac{12.975666}{L^2}
-\frac{71.048668}{L^3}\\
&-\frac{461.364417856444}{L^4}
-\frac{4331.1}{L^5}.
\end{aligned}
$$

For every starting prime

$$
p\geq2^{64},
$$

the condition

$$
\boxed{g\leq F(\log p)}
$$

is sufficient for Firoozbakht’s inequality.

This threshold depends only on the logarithm of the starting prime and does not require an exact computation of its prime index.

---

## 13. Strict Monotonicity of the Threshold

Differentiating the explicit rational expression gives

$$
\begin{aligned}
F'(L)
={}&2L-1+\frac{3.024334}{L^2}\\
&+\frac{25.951332}{L^3}
+\frac{213.146004}{L^4}\\
&+\frac{1845.457671425776}{L^5}
+\frac{21655.5}{L^6}.
\end{aligned}
$$

Every inverse-power contribution is positive.

Therefore,

$$
\boxed{F'(L)\gt0,\qquad L\geq1}
$$

and F is strictly increasing throughout the relevant range.

For any fixed boundary X in the range of application,

$$
p\geq X
\quad\Longrightarrow\quad
F(\log p)\geq F(\log X).
$$

This monotonicity permits a single numerical threshold to control an infinite tail of consecutive-prime gaps.

---

## 14. Exponential Refinement

The exponential sufficient criterion is strictly sharper than the linear criterion because

$$
e^z-1\gt z,\qquad z\gt0.
$$

For the Axler rational denominator, define

$$
E(L)=e^L
\left[
\exp\left(\frac{LB(L)}{e^L}\right)-1
\right].
$$

Using

$$
e^t-1\geq t+\frac{t^2}{2},
$$

one obtains

$$
\boxed{
E(L)\geq F(L)+\frac{F(L)^2}{2e^L}
\gt F(L)
}
$$

At the computational frontier 10²⁰, the displayed quadratic correction is approximately

$$
2.15\times10^{-14}.
$$

This improvement is too small to raise the sufficient even-gap cutoff from 2072 to 2074.

Failure of a sufficient criterion does not imply failure of Firoozbakht’s conjecture.

---

## 15. Necessary Conditions for a Counterexample

The contrapositive of the main analytical criterion gives

$$
\boxed{g\gt F(\log p)}
$$

as a necessary condition for a hypothetical counterexample beginning at

$$
p\geq2^{64}.
$$

In particular, for

$$
p\geq10^{20},
$$

monotonicity implies

$$
g\gt2073.63490038032952935\ldots
$$

Since gaps between consecutive odd primes are even, a hypothetical counterexample in this range must satisfy

$$
\boxed{g\geq2074}
$$

This is a necessary condition, not a sufficient condition for a counterexample.

---

## 16. Numerical Evaluation of the Main Threshold

The manuscript reports the following evaluations of F.

| Argument x | F(log x) |
|---|---:|
| 2⁶⁴ | 1922.49839885984210268… |
| 10²⁰ | 2073.63490038032952935… |
| 101412319996363309069 | 2074.91279188389439626… |
| 1.32 × 10²⁰ | 2099.00565865999303987… |

The two principal comparisons required by the global theorem are

$$
1724\lt F(64\log2)
$$

and

$$
2072\lt F(20\log10).
$$

These numerical values are evaluations of an explicit analytical expression, not assertions about the existence of particular prime gaps at the displayed arguments.

---

## 17. Integer Parity and the Gap-Size Cutoff

Every prime greater than 2 is odd.

Consequently, all consecutive-prime gaps after the initial pair (2, 3) are even.

If a sufficient continuous threshold T satisfies

$$
2m\lt T\lt2m+2,
$$

then every even gap through 2m is covered.

At the frontier 10²⁰,

$$
2072\lt F(20\log10)\lt2074.
$$

Therefore, the strongest even-gap cutoff supplied by this threshold is 2072.

This discretization explains why a modest improvement in the real-valued analytical threshold does not necessarily improve the integer gap-size result.

---

## 18. Small Exact Example

Consider the consecutive primes

$$
p_4=7,\qquad p_5=11.
$$

Firoozbakht’s inequality becomes

$$
11^4\lt7^5.
$$

Indeed,

$$
14641\lt16807.
$$

The equivalent logarithmic inequality is

$$
4\log(11/7)\lt\log7.
$$

The two sides are approximately 1.80794 and 1.94591, respectively.

---

## 19. Reported Prime Gap of Size 1724

The Prime Gap List Project records a consecutive-prime gap of size

$$
g=1724
$$

beginning at

$$
p=68068810283234182907.
$$

Since this starting prime exceeds 2⁶⁴,

$$
1724
\lt1922.4983988
\lt F(\log p).
$$

Thus the corresponding consecutive-prime pair satisfies Firoozbakht’s inequality independently of an exact evaluation of π(p).

---

## 20. Reported Prime Gap of Size 1854

The manuscript also considers the reported gap

$$
g=1854
$$

beginning at

$$
P_*=101412319996363309069.
$$

The analytical threshold at this point is

$$
F(\log P_*)
=2074.91279188389439626\ldots
$$

Hence

$$
1854\lt F(\log P_*),
$$

and this individual consecutive-prime pair satisfies Firoozbakht’s inequality.

Verification of this individual gap does not establish exhaustive coverage of every preceding gap.

---

## 21. Exact Prime-Counting Benchmark at 10²⁰

The manuscript uses the known exact value

$$
\pi(10^{20})=2220819602560918840.
$$

Substitution into the exact exponential expression gives

$$
10^{20}
\left[
\exp\left(
\frac{\log(10^{20})}{\pi(10^{20})}
\right)-1
\right]
$$

with numerical value

$$
2073.63541850840987\ldots
$$

For comparison, the Axler-based linear threshold is

$$
2073.63490038032952935\ldots
$$

Because 10²⁰ is not itself prime, this calculation is an analytical benchmark rather than a direct application of Firoozbakht’s conjecture at a prime.

---

## 22. Published Computational Inputs

The main theorem explicitly separates the analytical implication from its computational premises.

### Condition C1 — Previously verified initial range

Published results cited in the manuscript establish Firoozbakht’s inequality for every consecutive-prime pair whose starting prime satisfies

$$
p\lt2^{64}.
$$

### Condition C2 — Intermediate prime-gap coverage

The Prime Gap List Project’s reported exhaustive analysis through 10²⁰ is required to establish that every consecutive-prime gap beginning in

$$
2^{64}\leq p\lt10^{20}
$$

has size at most 1724.

This condition explicitly includes any consecutive-prime gap crossing the upper endpoint 10²⁰.

The terminal-coverage interpretation remains a documentary condition requiring confirmation in Version 1.

---

## 23. Main Theorem — Global Gap-Size Criterion

**Theorem 1.**

Assume the computational inputs C1 and C2 as precisely stated in the manuscript.

If two consecutive primes satisfy

$$
p_{n+1}-p_n\leq2072,
$$

then

$$
\boxed{p_{n+1}^{n}\lt p_n^{n+1}}
$$

or, equivalently,

$$
\boxed{
p_{n+1}^{1/(n+1)}
\lt
p_n^{1/n}
}
$$

The conclusion is global with respect to the location of the consecutive-prime pair.

It is restricted by gap size, not by an upper bound on the starting prime.

The theorem is a rigorous implication from C1 and C2, with the computational endpoint-coverage condition explicitly retained.

---

## 24. Three-Region Proof Strategy

The proof partitions the prime line into three regions.

### Region I — Previously verified initial segment

$$
p\lt2^{64}.
$$

Firoozbakht’s inequality follows from C1.

### Region II — Intermediate computational segment

$$
2^{64}\leq p\lt10^{20}.
$$

Condition C2 gives

$$
g\leq1724.
$$

Monotonicity then yields

$$
g\leq1724
\lt F(64\log2)
\leq F(\log p).
$$

The analytical criterion establishes the required inequality.

### Region III — Analytically controlled infinite tail

$$
p\geq10^{20}.
$$

For any gap satisfying the theorem’s hypothesis,

$$
g\leq2072
\lt F(20\log10)
\leq F(\log p).
$$

The same analytical criterion applies.

Together, the three regions exhaust all possible starting primes.

---

## 25. Comparison with Earlier Results

| Research source | Quantitative scope | Logical significance |
|---|---|---|
| Kourbatov, 2015 | p below 4 × 10¹⁸ | Finite-range verification |
| Visser, 2019 | p below 2⁶⁴ | Finite-range verification |
| Kourbatov, 2023 addendum | p below 2⁶⁴; g below 1920 | Global exclusion through even gap 1918 |
| Prime Gap List Project, 2026 | Reported frontier 10²⁰ | Computational prime-gap data |
| Present research, V1 | g at most 2072 | Conditional global gap-size criterion |

The difference between the two reported global even-gap thresholds is

$$
2072-1918=154.
$$

The comparison concerns specific published thresholds and does not establish that all subsequent literature has been superseded.

---

## 26. Comparison with Kourbatov’s Local Criterion

Kourbatov’s sufficient inequality has the form

$$
g\lt(\log p)^2-\log p-1.17,
\qquad p\geq29.
$$

The Axler-based threshold developed here contains additional negative inverse-power contributions.

At the large logarithmic arguments relevant to the main theorem, the Axler-based threshold is smaller than

$$
L^2-L-1.17.
$$

Accordingly, the claimed quantitative extension does not arise from an intrinsically stronger local inequality.

It arises from combining a specified explicit analytical estimate with a later reported computational frontier.

This distinction is important when assessing the mathematical contribution and novelty of the research.

---

## 27. General Verified-Range Transfer Principle

**Lemma 2.**

Let

$$
X_0\lt X_1,
$$

with

$$
\log X_0\geq64\log2.
$$

Suppose that:

1. Firoozbakht’s inequality has been verified for every starting prime below X₀.
2. Every consecutive-prime gap beginning in the interval from X₀ inclusive to X₁ exclusive has size at most M.
3. The intermediate maximum satisfies

$$
M\lt F(\log X_0).
$$

Then every consecutive-prime gap satisfying

$$
\boxed{g\lt F(\log X_1)}
$$

obeys Firoozbakht’s inequality.

The proof follows by combining the verified initial range, the intermediate gap bound, and monotonicity of the analytical threshold on the infinite tail.

This transfer principle provides a reusable framework for future computational extensions.

---

## 28. Critical Starting-Prime Thresholds

For a fixed positive even gap size g, define the critical large starting-point threshold Xg by

$$
F(\log X_g)=g.
$$

Strict monotonicity implies that every gap of size g beginning at or beyond this threshold automatically satisfies Firoozbakht’s inequality.

The manuscript reports the following numerical solutions.

| Gap size | Critical starting-point threshold |
|---:|---:|
| 2074 | 1.004015316579167 × 10²⁰ |
| 2076 | 1.026292419157484 × 10²⁰ |
| 2078 | 1.049052727327803 × 10²⁰ |

These values identify the analytical boundaries beyond which the respective fixed gap sizes are automatically covered.

---

## 29. Prospective Extension to Gap Size 2074

Assuming C1 and C2, extending the global result through gap size 2074 requires establishing that no gap of exactly 2074 begins in the interval

$$
10^{20}\leq p\lt X_{2074},
$$

where

$$
X_{2074}
\approx1.004015316579167\times10^{20}.
$$

Beyond this boundary, the analytical criterion already covers gaps of size 2074.

A first known occurrence at a later location is not, by itself, a certificate of absence throughout the required interval.

The manuscript documents an inquiry submitted to the Prime Gap List Project concerning the necessary coverage information.

**Research inquiry:**

https://github.com/primegap-list-project/prime-gap-list/issues/41

---

## 30. Prospective Extension to Gap Size 2098

At the larger boundary

$$
X=1.32\times10^{20},
$$

the analytical threshold satisfies

$$
F(\log X)=2099.00565865999303987\ldots
$$

Consequently, every even gap through 2098 beginning at or beyond this boundary satisfies the analytical sufficient criterion.

However, a global extension through gap size 2098 additionally requires adequate verified coverage of the intervening region.

The value 2098 is therefore a prospective research target, not a global theorem established in Version 1.

---

## 31. Boundary-Crossing Prime Gaps

A central computational issue concerns consecutive-prime pairs crossing an exhaustive-search boundary.

Suppose X is a computational frontier and p is the largest prime below X.

Let q be the next prime.

If

$$
p\lt X\leq q,
$$

then the gap

$$
g=q-p
$$

may not appear in a computational list restricted to pairs whose two endpoints are both below X.

Therefore, exhaustive coverage of pairs with both endpoints below X does not automatically imply exhaustive coverage of all gaps whose starting prime is below X.

This distinction is essential for the precise formulation of C2.

---

## 32. Terminal Prime Certification

The boundary-crossing issue can be resolved through appropriate computational documentation or an explicit certificate identifying the consecutive primes straddling the boundary.

For the frontier

$$
X=10^{20},
$$

such a certificate would establish the relevant terminal gap directly.

The required evidence must establish consecutiveness and the gap size, rather than merely identifying two primes on opposite sides of the boundary.

The unresolved endpoint question does not invalidate the analytical implication.

It identifies the precise additional computational evidence required to remove the outstanding coverage qualification.

---

## 33. Arithmetic Reproducibility

The key numerical comparisons depend only on the explicit rational expression F and enclosures of logarithms.

If

$$
a\leq L\leq b,
\qquad a\geq1,
$$

then monotonicity gives

$$
F(a)\leq F(L)\leq F(b).
$$

The manuscript identifies the rational enclosures

$$
44.3614\lt64\log2\lt44.3615
$$

and

$$
46.0517\lt20\log10\lt46.0518.
$$

These are sufficient to establish

$$
F(64\log2)\gt1922
$$

and

$$
F(20\log10)\gt2073.
$$

The principal theorem requires only the weaker comparisons

$$
F(64\log2)\gt1724
$$

and

$$
F(20\log10)\gt2072.
$$

Thus the analytical threshold comparisons have comfortable numerical margins and can be certified without computing π(x) or running an independent prime sieve.

---

## 34. Machine-Checkable Certification

A fully machine-checkable arithmetic certificate may be constructed using:

- Rigorous rational enclosures of logarithms.
- Exact rational evaluation of the threshold function.
- Monotonicity-based interval bounds.
- Directed-rounding interval arithmetic.
- Explicit verification of source validity conditions.
- Documentary or computational certification of terminal gap coverage.

The decimal evaluations reported in the manuscript are supplementary numerical diagnostics.

The principal proof requires only the stated strict threshold comparisons.

The manuscript does not claim that a complete independent machine-checkable prime-gap certificate has already been produced.

---

## 35. Analytical and Computational Contributions

The principal contributions documented in this research are:

- A unified prime-counting upper-bound criterion.
- Exact exponential and linear sufficient inequalities.
- Explicit Dusart-based gap thresholds.
- Axler-based inverse-logarithmic gap thresholds.
- A rational monotone sufficient threshold.
- Necessary conditions for hypothetical counterexamples.
- A conditional global exclusion criterion through gap size 2072.
- A three-region analytical and computational proof strategy.
- A general verified-range transfer lemma.
- Numerical critical thresholds for larger even gaps.
- Explicit identification of the terminal boundary-coverage issue.
- A reproducible arithmetic framework for future extensions.

---

## 36. Research Scope and Limitations

The distinction between established analytical implications, computational premises, and prospective extensions is fundamental.

| Research statement | Status in Version 1 |
|---|---|
| Exact logarithmic reformulation | Established |
| General sufficient criterion | Established |
| Axler-based analytical threshold | Established from the cited estimate |
| Strict monotonicity | Established |
| Counterexample exclusion through gap 2072 for p at least 10²⁰ | Analytical consequence |
| Global gap-size criterion through 2072 | Conditional on C1–C2 |
| Terminal computational coverage | Requires documentary confirmation |
| Global extension through 2074 | Prospective |
| Global extension through 2098 | Prospective |
| Unrestricted Firoozbakht conjecture | Open |
| Independent exhaustive prime-gap sieve | Not claimed |

The work does not establish that every consecutive-prime pair above 10²⁰ satisfies Firoozbakht’s conjecture.

It also does not extend the verified range of the stronger Nicholson or Farhadian conjectures.

An independent assessment of novelty and relevant subsequent literature remains appropriate before journal submission.

---

## 37. Research Materials

This directory is intended to preserve the Version 1 research materials, including:

- The original research manuscript in PDF format.
- The original Zenodo research archive.
- The revised LaTeX source.
- This comprehensive research README.

The original archived publication is available through the permanent DOI:

https://doi.org/10.5281/zenodo.24368695

The Zenodo record provides the canonical publication reference for this version.

---

## 38. Citation

If this research is relevant to your work, please cite:

Banazadeh, F. (2026). *A Global Verification Criterion for Firoozbakht’s Conjecture for Prime Gaps up to 2072: Explicit Prime-Counting Bounds and Computational Data up to 10²⁰*. Version 1. Zenodo.

https://doi.org/10.5281/zenodo.24368695

### BibTeX

```bibtex
@misc{banazadeh2026firoozbakht2072v1,
  author       = {Banazadeh, Farhad},
  title        = {A Global Verification Criterion for
                  Firoozbakht's Conjecture for Prime
                  Gaps up to 2072},
  year         = {2026},
  month        = nov,
  version      = {1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24368695},
  url          = {https://doi.org/10.5281/zenodo.24368695}
}
```

---

## 39. References

1. Dusart, P. (2010). *Estimates of Some Functions over Primes without R.H.*

   https://arxiv.org/abs/1002.0442

2. Axler, C. *New bounds for the prime counting function π(x).*

   https://arxiv.org/abs/1409.1780

3. Axler, C. (2024). *Effective Estimates for Some Functions Defined over Primes.* Integers, 24, A34.

   https://math.colgate.edu/~integers/y34/y34.pdf

4. Kourbatov, A. (2015, with 2023 addendum). *Verification of the Firoozbakht conjecture for primes up to four quintillion.*

   https://arxiv.org/abs/1503.01744

5. Kourbatov, A. (2015). *Upper Bounds for Prime Gaps Related to Firoozbakht’s Conjecture.* Journal of Integer Sequences, 18, Article 15.11.2.

   https://cs.uwaterloo.ca/journals/JIS/VOL18/Kourbatov/kourb7.html

6. Visser, M. (2019). *Verifying the Firoozbakht, Nicholson, and Farhadian Conjectures up to the 81st Maximal Prime Gap.* Mathematics, 7, 691.

   https://www.mdpi.com/2227-7390/7/8/691

7. Prime Gap List Project. *Exhaustively analyzed gaps.*

   https://primegap-list-project.github.io/fully-analyzed/

8. Prime Gap List Project. *Prime gap lists and records.*

   https://primegap-list-project.github.io/lists/

9. Banazadeh, F. (2026). *Inquiry about exhaustive prime-gap coverage near 10²⁰.* Prime Gap List Project, GitHub Issue #41.

   https://github.com/primegap-list-project/prime-gap-list/issues/41

---

## 40. Author and Research Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

Research interests include number theory, prime numbers, Diophantine equations, mathematical inequalities, integer sequences, and computational mathematics.

- ORCID: https://orcid.org/0009-0004-7023-0298
- DataCite Commons: https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- GitHub: https://github.com/FarhadBanazadeh
- OEIS: https://oeis.org/wiki/User:Farhad_Banazadeh
- Zenodo publication: https://doi.org/10.5281/zenodo.24368695

---

## 41. Keywords

Firoozbakht’s Conjecture · Prime Gaps · Consecutive Primes · Prime-Counting Function · Number-Theoretic Inequalities · Explicit Prime-Counting Bounds · Dusart Inequalities · Axler Bounds · Global Gap-Size Criterion · Prime Gaps up to 2072 · Counterexample Exclusion · Computational Number Theory · Analytic Number Theory · Inverse-Logarithmic Expansions · Monotone Thresholds · Prime Gap List Project · Verified-Range Transfer · Boundary-Crossing Prime Gaps · Arithmetic Certification · Mathematical Reproducibility

---

**Research Version:** V1 — 19 November 2026

**Permanent DOI:** https://doi.org/10.5281/zenodo.24368695

**Author:** Farhad Banazadeh
