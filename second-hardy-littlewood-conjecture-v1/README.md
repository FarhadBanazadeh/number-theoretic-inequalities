# The Second Hardy–Littlewood Conjecture, π(a)+π(b) ≥ π(a+b) — Version 1

## Strictness for Almost All Starting Points and in Explicit Finite Regions

An analytical, arithmetic, and computational investigation of the second Hardy–Littlewood conjecture, with simultaneous strictness results, quantitative exceptional-set estimates, admissible prime configurations, explicit finite inequalities, and reproducible mathematical certificates.

---

## 1. Publication Information

| Field | Information |
|---|---|
| Author | Farhad Banazadeh |
| Research area | Analytic Number Theory |
| Version | V1 |
| Publication date | November 29, 2026 |
| Publication type | Research preprint |
| Manuscript length | 88 pages |
| Repository | Number-Theoretic Inequalities |
| DOI | [10.5281/zenodo.24744616](https://doi.org/10.5281/zenodo.24744616) |
| ORCID | [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298) |
| Publication archive | Zenodo |

## 2. Research Overview

This research investigates the second Hardy–Littlewood conjecture through a unified framework combining explicit prime-counting inequalities, admissible configurations, sieve theory, short-interval estimates, factorial moments, asymptotic analysis, and exact-arithmetic computational certificates.

The principal objective is to establish strictness of the prime-counting inequality over substantial arithmetic and analytic regions and to quantify the exceptional starting points for which strictness may fail.

The research distinguishes between:

- Strict inequality.
- Equality.
- Violations of the non-strict conjecture.
- Exceptional starting points.
- Exceptional pairs.
- Unconditional finite criteria.
- Conditional consequences of admissible prime configurations.

The unrestricted second Hardy–Littlewood conjecture is not resolved by this work.

## 3. Mathematical Definition

Let

$$
\pi(x)=\sum_{p\leq x}1
$$

denote the prime-counting function, where the sum runs over primes.

The second Hardy–Littlewood conjecture asserts that

$$
\pi(a+b)\leq\pi(a)+\pi(b)
$$

for all integers

$$
a,b\geq2.
$$

By symmetry, the investigation assumes

$$
a\geq b\geq2.
$$

The stronger inequality studied in this publication is

$$
\boxed{\pi(a)+\pi(b)>\pi(a+b).}
$$

This strict inequality is established under specified hypotheses rather than universally.

## 4. Prime Counts in Translated Intervals

Define

$$
N(a,b)=\pi(a+b)-\pi(a).
$$

Thus, the quantity N(a,b) counts the primes in the interval

$$
(a,a+b].
$$

The second Hardy–Littlewood conjecture is equivalent to

$$
N(a,b)\leq\pi(b).
$$

The strict version is equivalent to

$$
N(a,b)<\pi(b).
$$

This formulation converts the original conjecture into a comparison between the number of primes in an initial interval and the number of primes in a translated interval of the same length.

## 5. The Prime-Counting Difference Function

The central arithmetic quantity is

$$
D(a,b)=\pi(a)+\pi(b)-\pi(a+b).
$$

Equivalently,

$$
D(a,b)=\pi(b)-N(a,b).
$$

The three possible cases are:

| Condition | Interpretation |
|---|---|
| D(a,b) > 0 | Strict inequality |
| D(a,b) = 0 | Equality |
| D(a,b) < 0 | Violation of the second Hardy–Littlewood conjecture |

This distinction is maintained throughout the analytical and computational investigation.

## 6. Historical Background

The second Hardy–Littlewood conjecture originates in the classical investigation of additive problems involving prime numbers.

Earlier contributions include work by:

- G. H. Hardy and J. E. Littlewood.
- Andrzej Schinzel and Wacław Sierpiński.
- S. L. Segal.
- L. Panaitopol.
- Douglas Hensley and Ian Richards.
- V. Udrescu.
- Pierre Dusart.
- Christian Axler.
- Emre Alkan.
- Chahal, Elma, Fellini, Vatwani, and Vo.

The present research builds upon this literature while emphasizing simultaneous strictness over all eligible lengths associated with an individual starting point.

## 7. Principal Research Results

The principal results include:

1. Simultaneous strictness for a set of starting points of natural density one.
2. A two-term asymptotic formula for exceptional starting points.
3. An exact endpoint formula for length-two equalities.
4. Quantitative bounds for additional exceptional starting points.
5. Stronger bounds for violations of the non-strict conjecture.
6. Independent admissibility computations through length 500.
7. Finite splitting certificates through length 532.
8. Extended bounds using tabulated minimal admissible widths.
9. Explicit square-root-scale sufficient conditions.
10. Explicit logarithmic square-root-scale sufficient conditions.
11. Quantitative results for variable power lengths.
12. Arithmetic and sieve certificates.
13. Exact-rational verification of numerical thresholds.

## 8. Simultaneous Strictness for Almost All Starting Points

The principal asymptotic result establishes that the inequality

$$
D(a,b)>0
$$

holds simultaneously for every integer length

$$
2\leq b\leq a
$$

on a set of starting points a having natural density one.

Define

$$
\mathcal{S}=\{a\geq2:D(a,b)>0\text{ for every }2\leq b\leq a\}.
$$

Then

$$
\boxed{\lim_{X\to\infty}\frac{|\mathcal{S}\cap[1,X]|}{X}=1.}
$$

This result concerns the projection of exceptional pairs onto their starting points.

It is stronger in quantifier structure than a statement asserting strictness merely for almost all pairs.

## 9. Exceptional Starting Points

For an integer X at least 2, define

```math
E_{\mathrm{all}}(X)=\left|\lbrace X \lt a \leq 2X:\exists b,\ 2\leq b\leq a,\ D(a,b)\leq 0\rbrace\right|
```

Define the length-two exceptional count by

```math
E_2(X)=\left|\lbrace X \lt a\leq 2X:D(a,2)=0\rbrace\right|
```

Finally, define

```math
V(X)=\left|\lbrace X \lt a\leq 2X:\exists b,\ 2\leq b\leq a,\ D(a,b)\lt 0\rbrace\right|
```

These counting functions distinguish all failures of strictness from genuine violations of the original non-strict conjecture.

## 10. Two-Term Exceptional-Set Asymptotic

Theorem 1 establishes

$$
\boxed{
E_{\mathrm{all}}(X)=
\frac{2X}{\log X}
+\frac{2(1-2\log2)X}{(\log X)^2}
+O\left(\frac{X}{(\log X)^3}\right).
}
$$

The leading and second-order terms arise from the elementary length-two equality mechanism.

In particular,

$$
E_{\mathrm{all}}(X)\sim\frac{2X}{\log X}.
$$

Consequently, the proportion of exceptional starting points in a dyadic block tends to zero.

## 11. Length-Two Equalities

Since

$$
\pi(2)=1,
$$

one has

$$
D(a,2)=1-N(a,2).
$$

For every integer a at least 2, the interval (a,a+2] contains at most one prime.

Therefore,

$$
D(a,2)\geq0.
$$

For every prime p at least 5, taking

$$
a=p-1
$$

gives

$$
D(p-1,2)=0.
$$

Likewise,

$$
D(p-2,2)=0.
$$

Hence infinitely many starting points fail the strict inequality.

This does not constitute a violation of the non-strict conjecture.

## 12. Exact Formula for Length-Two Exceptions

The exact endpoint identity is

$$
E_2(X)=\pi(2X+1)-\pi(X+1)
+\pi(2X+2)-\pi(X+2).
$$

The two terms count primes occurring at the two possible offsets in a length-two interval.

Using the prime number theorem gives

$$
E_2(X)=
\frac{2X}{\log X}
+\frac{2(1-2\log2)X}{(\log X)^2}
+O\left(\frac{X}{(\log X)^3}\right).
$$

Thus, length-two equalities account for the principal asymptotic contribution to the complete exceptional set.

## 13. Additional Exceptional Starting Points

Using the independent admissibility search and the finite splitting certificate, the publication establishes

$$
\boxed{
0\leq E_{\mathrm{all}}(X)-E_2(X)
=O\left(\frac{X}{(\log X)^{99}}\right).
}
$$

This estimate measures the additional starting points introduced by considering all eligible lengths instead of length two alone.

It does not count additional exceptional pairs at starting points already included in E₂(X).

## 14. Violations of the Non-Strict Conjecture

The corresponding estimate for genuine violations is

$$
\boxed{
V(X)=O\left(\frac{X}{(\log X)^{100}}\right).
}
$$

This result establishes a strong upper bound on the number of starting points admitting any length for which

$$
\pi(a+b)>\pi(a)+\pi(b).
$$

The estimate does not establish that such violations are impossible or that their total number is finite.

## 15. Improved Exceptional-Set Bounds

Corollary 7 uses the exact minimal admissible widths reported by T. J. Engelsma.

With these additional computational inputs, the bounds improve to

$$
\boxed{
E_{\mathrm{all}}(X)-E_2(X)
=O\left(\frac{X}{(\log X)^{223}}\right)
}
$$

and

$$
\boxed{
V(X)=O\left(\frac{X}{(\log X)^{310}}\right).
}
$$

The two levels of results are summarized below.

| Computational input | Additional exceptions | Violations |
|---|---|---|
| Independent search and splitting certificate | O(X/(log X)^99) | O(X/(log X)^100) |
| Engelsma's minimal-width table | O(X/(log X)^223) | O(X/(log X)^310) |

Both levels also depend on the analytic estimates developed and cited in the publication.

The stronger exponents use previously reported exact admissible-width computations rather than an independent reproduction of the complete larger search.

## 16. Admissible Prime Configurations

A finite set of integers is admissible if it omits at least one residue class modulo every prime.

For a positive integer b, define

$$
M(b)=\max\{|A|:A\subseteq\{1,\ldots,b\},\ A\text{ admissible}\}.
$$

This is the classical extremal quantity associated with the work of Hensley and Richards.

For integers a at least b, every prime in the interval (a,a+b] exceeds b.

The set of its prime offsets is therefore admissible.

Consequently,

$$
\boxed{N(a,b)\leq M(b).}
$$

It follows that

$$
D(a,b)\geq\pi(b)-M(b).
$$

This inequality connects finite combinatorial computations with uniform prime-counting inequalities.

## 17. Exact Classification Through Length 500

The independent exhaustive search establishes

$$
M(b)\leq\pi(b)
$$

for every integer length

$$
2\leq b\leq500.
$$

Equality between the extremal admissible count and the prime-counting function occurs precisely at

$$
\boxed{b\in\{2,3,4,9,10\}.}
$$

Therefore, for every integer a at least b,

$$
D(a,b)\geq0
$$

throughout this range.

Moreover, strictness holds at every length other than the five listed values.

In particular,

$$
\boxed{D(a,b)>0\quad(11\leq b\leq500,\ a\geq b).}
$$

The classification concerns the exact admissibility obstruction, not merely a finite scan of starting points.

## 18. Distribution of Admissibility Margins

The exhaustive search produces the following distribution of

$$
\pi(b)-M(b)
$$

for the 499 integer lengths from 2 through 500.

| Margin | Number of lengths |
|---:|---:|
| 0 | 5 |
| 1 | 38 |
| 2 | 92 |
| 3 | 160 |
| 4 | 154 |
| 5 | 46 |
| 6 | 4 |
| Total | 499 |

No negative margin occurs in this range.

The results were independently reproduced using a second implementation based on a wheel modulo 210.

## 19. Reduction of Short-Length Equalities

The five potentially exceptional short lengths are

$$
2,\ 3,\ 4,\ 9,\ 10.
$$

The publication establishes that, for these lengths,

$$
D(a,b)=0
\Longrightarrow
D(a,2)=0.
$$

For lengths 3 and 4, equality requires a suitable pair of primes separated by two.

For length 9, the relevant admissible four-point configuration is

$$
\{1,3,7,9\}.
$$

At length 10, its translate by one is also possible.

In every case, an equality forces a prime to occur within the first two positions of the translated interval.

This explains why these short lengths do not create additional exceptional starting points outside the length-two exceptional set.

## 20. Finite Splitting Certificate Through Length 532

Admissibility is preserved under taking subsets and translating configurations.

Consequently,

$$
M(b+c)\leq M(b)+M(c).
$$

Using

$$
M(500)=90
$$

gives

$$
M(500+t)\leq90+M(t)
$$

for integers t from 1 through 32.

The resulting certificate establishes strictness for

$$
501\leq b\leq530
$$

and non-strictness for

$$
b\in\{531,532\}.
$$

These conclusions hold uniformly for all integers a at least b.

The certificate does not determine whether equality actually occurs at lengths 531 or 532.

## 21. Combined Short-Length Results

The independent search and splitting certificate together establish

$$
\boxed{D(a,b)\geq0\quad(2\leq b\leq532,\ a\geq b).}
$$

They also establish

$$
\boxed{D(a,b)>0\quad(11\leq b\leq530,\ a\geq b).}
$$

These are uniform statements over unbounded starting points.

They are not restricted to a finite upper bound on a.

## 22. Sharp Quantitative Margin at Length 20

The exact admissibility computation gives

$$
M(20)=6.
$$

Since

$$
\pi(20)=8,
$$

one obtains

$$
\boxed{D(a,20)\geq2\quad(a\geq20).}
$$

The bound is attained at

$$
a=27.
$$

The six primes in the interval (27,47] are

$$
29,\ 31,\ 37,\ 41,\ 43,\ 47.
$$

Thus,

$$
D(27,20)=2.
$$

This demonstrates that the quantitative lower bound is sharp.

## 23. Minimal Admissible Diameters

Let H(k) denote the least diameter of an admissible configuration containing k integers.

Then

$$
M(b)\geq k
\Longleftrightarrow
H(k)\leq b-1.
$$

Writing

$$
w_k=H(k)+1
$$

gives the equivalent inversion formula

$$
M(b)=\max\{k:w_k\leq b\}.
$$

This correspondence permits exact minimal-width tables to be converted into upper bounds for prime counts in translated intervals.

The two critical cardinalities are

$$
k=\pi(b)
$$

and

$$
k=\pi(b)+1.
$$

They distinguish admissibility obstructions to strictness from admissibility obstructions to the non-strict conjecture.

## 24. Extended Admissibility Results Through Length 2046

Using Engelsma's reported minimal admissible widths, together with the independent computation through length 500, the publication establishes

$$
M(b)\leq\pi(b)
$$

through length 2046.

Within the additional range from 501 through 2046, equality between M(b) and π(b) occurs only at

$$
1417\leq b\leq1422.
$$

The relevant numerical values include

$$
\pi(1417)=223
$$

and

$$
w_{305}=2047.
$$

These extended finite inputs lead to the exceptional-set exponents 223 and 310.

The underlying minimal-width computations beyond the independently searched range are inherited from the cited literature.

## 25. Conditional Prime-Tuple Obstructions

Admissibility alone does not establish the existence of a translate consisting entirely of primes.

The Hardy–Littlewood prime-tuples conjecture predicts infinitely many prime translates of each fixed admissible configuration.

The publication includes an explicit admissible configuration at length

$$
b=19001
$$

with cardinality

$$
2171>\pi(19001).
$$

Under the prime-tuples conjecture, such a configuration yields violations of the second Hardy–Littlewood conjecture.

This consequence is conditional.

It is not presented as an explicitly located counterexample to the non-strict inequality.

## 26. Upper-Sieve Framework

The analytical investigation employs nonnegative quadratic sieve weights of the form

$$
W(n)=\left(\sum_{d\mid n}\lambda_d\right)^2.
$$

The weights are chosen so that

$$
W(p)=1
$$

for primes exceeding the sieve level.

For a suitable finite sieve domain, the quadratic form has minimum

$$
\frac{1}{G}.
$$

The optimizing coefficients satisfy the bound

$$
|\lambda_d|\leq1.
$$

This framework supplies a nonnegative majorant for prime counts in short intervals.

## 27. Uniform Upper-Sieve Mean Square

For a fixed parameter

```math
0 \lt \delta \lt \frac{1}{4}
```

take

```math
R = \lfloor X^{\delta} \rfloor
```

The publication establishes a centered mean-square estimate of the form

```math
\sum_{X \lt a \leq 2X} \left(\sum_{j=1}^{h} W(a+j) - \frac{h}{G}\right)^2 = O_{\delta}\left(Xh(\log X)^{15}\right)
```

where

```math
G \sim \delta \log X
```

The proof combines divisor expansions, Fourier coefficients, rational-frequency separation, and elementary bounds for divisor functions.

This estimate controls upper-tail events for short translated intervals.

## 28. Fixed-Order Factorial Moments

For every fixed integer order

```math
r \geq 2
```

uniformly for integer lengths satisfying

```math
1 \leq h \leq X
```

the publication establishes

```math
\sum_{X \lt a \leq 2X} \binom{N(a,h)}{r} = O_r\left(\frac{Xh^r}{(\log X)^r}\right)
```

The proof uses upper-bound sieve estimates for prime configurations and averaged arithmetic factors associated with differences between offsets.

These factorial moments are central to obtaining the high logarithmic exponents in the exceptional-set bounds.

## 29. Short-Interval Estimates

The investigation uses the short-interval results of Guth and Maynard.

The relevant exponent thresholds are:

| Type of estimate | Length exponent |
|---|---:|
| Almost-all short-interval estimate | 2/15, with positive exponent slack |
| Pointwise short-interval estimate | 17/30, with positive exponent slack |

The publication combines these estimates with finite admissibility and sieve methods to cover all eligible lengths.

Longer intervals are subdivided when necessary to remain within the applicable short-interval ranges.

## 30. Simultaneous Length Decomposition

The proof of Theorem 1 separates the possible lengths into several regimes:

- Certified finite lengths.
- Remaining fixed lengths.
- Polylogarithmic lengths.
- Intermediate lengths controlled by the upper-sieve mean square.
- Short intervals controlled by almost-all estimates.
- Larger intervals controlled by pointwise estimates and subdivision.

This decomposition ensures that the simultaneous quantifier over every integer length is retained.

The argument does not rely on treating individual length events as independent.

## 31. Variable Power-Length Families

Consider

$$
b(a)=\lfloor Ka^\alpha\rfloor,
$$

where K is positive and

$$
0<\alpha<1.
$$

The publication establishes quantitative conditions under which

$$
D(a,b(a))\geq\eta\pi(b(a))
$$

for a prescribed positive relative margin η.

For

$$
0<\alpha<\frac14
$$

and

$$
0<\eta<1-4\alpha,
$$

the number of failures in a dyadic block is

$$
O_{K,\alpha,\eta}\left(X^{1-\alpha}(\log X)^{17}\right).
$$

## 32. Stronger Power-Length Estimates

For

$$
\frac{2}{15}<\alpha<1
$$

and

$$
0<\eta<1-\alpha,
$$

the relative-margin inequality holds outside an exceptional set of size

$$
O_{K,\alpha,\eta}
\left(X\exp\left(-(\log X)^{1/4}\right)\right).
$$

Furthermore, when

$$
\frac{17}{30}<\alpha<1,
$$

the inequality holds throughout sufficiently large dyadic blocks.

In this pointwise range,

$$
\frac{D(a,b(a))}{\pi(b(a))}
=1-\alpha+o(1)
$$

uniformly.

## 33. Explicit Finite Strictness Regions

Theorem 2 establishes explicit sufficient conditions for

$$
D(a,b)>0.
$$

These regions are obtained from rigorous comparisons between lower bounds for π(b) and upper bounds for the prime count in the translated interval.

The numerical coefficients are sufficient thresholds.

Their optimality is not asserted.

## 34. Finite Region Through 10¹⁹

For integers a and b satisfying

$$
a\geq b\geq88789
$$

and

$$
a+b\leq10^{19},
$$

the condition

$$
\boxed{b\geq1.686437\sqrt{a}}
$$

implies

$$
\boxed{\pi(a)+\pi(b)>\pi(a+b).}
$$

The proof uses asymmetric Chebyshev-function estimates, explicit lower bounds for the prime-counting function, logarithmic-integral expansions, and exact endpoint comparisons.

The result includes strictness at the stated threshold.

## 35. Finite Region Through 1.101 × 10²⁶

Suppose that

$$
a\geq b\geq2,
$$

$$
a\geq5\cdot10^{18},
$$

and

$$
a+b\leq1.101\cdot10^{26}.
$$

Then the sufficient condition

$$
\boxed{b\geq382.278\sqrt{a}}
$$

implies

$$
\boxed{\pi(a)+\pi(b)>\pi(a+b).}
$$

This finite result uses Johnston's explicit estimates and the published verification of Riemann-zeta zeros to a finite height.

It does not assume the full Riemann hypothesis.

The finite upper endpoint remains an essential part of the result.

## 36. Logarithmic Square-Root Thresholds

On the larger finite domain specified above, the condition

$$
\boxed{
b\geq0.112583\sqrt{a}(\log a)^2
}
$$

also implies strictness.

When the lower endpoint is increased to

$$
a\geq10^{19},
$$

the sufficient coefficient improves to

$$
\boxed{
b\geq0.1122672\sqrt{a}(\log a)^2.
}
$$

The manuscript provides additional coefficients associated with further specified lower endpoints.

All logarithms in these criteria are natural logarithms.

## 37. Summary of Principal Finite Criteria

| Lower endpoint | Upper bound on a+b | Sufficient condition |
|---|---|---|
| b ≥ 88,789 | 10¹⁹ | b ≥ 1.686437√a |
| a ≥ 5 × 10¹⁸ | 1.101 × 10²⁶ | b ≥ 382.278√a |
| a ≥ 5 × 10¹⁸ | 1.101 × 10²⁶ | b ≥ 0.112583√a(log a)² |
| a ≥ 10¹⁹ | 1.101 × 10²⁶ | b ≥ 0.1122672√a(log a)² |

Each row is subject to the common assumption that a and b are integers with a ≥ b ≥ 2.

These are sufficient analytic regions, not claims of exhaustive verification of every pair below the corresponding upper endpoint.

## 38. Prime-Counting Lower Bounds

The explicit finite criteria employ truncated logarithmic expansions of the form

$$
L_m(x)=x\sum_{j=0}^{m-1}\frac{j!}{(\log x)^{j+1}}.
$$

A corresponding comparison function is

$$
P_m(a,b)=(\log a)L_m(b)-b.
$$

The investigation combines these expressions with published explicit estimates and certified numerical margins.

The applicable lower endpoints of the inherited inequalities are retained throughout the proofs.

## 39. Chebyshev Functions

The first Chebyshev function is

$$
\vartheta(x)=\sum_{p\leq x}\log p.
$$

The second Chebyshev function is

$$
\psi(x)=\sum_{p^k\leq x}\log p.
$$

For translated intervals, one has

$$
(\log a)N(a,b)\leq\vartheta(a+b)-\vartheta(a).
$$

The monotonicity of the difference between ψ and ϑ also permits the use of appropriate bounds for ψ.

These comparisons convert weighted prime-count estimates into sufficient criteria for strictness.

## 40. Exact-Arithmetic Verification

The numerical threshold certificates use rational interval endpoints to establish the required inequalities.

The computational methodology includes:

- Rational enclosures for logarithmic quantities.
- Certified endpoint comparisons.
- Monotonicity arguments.
- Explicit error bounds.
- Integer rounding.
- Verification of strictly positive numerical margins.
- Independent high-precision decimal cross-checks.

The decimal evaluations support numerical inspection, while the rational certificates establish the required signs.

The underlying published Chebyshev tables and verified zero-height computations are inherited inputs.

## 41. Arithmetic and Sieve Certificates

Appendix A develops additional sufficient criteria using:

- Binomial coefficient divisibility.
- Removal of known small prime factors.
- Auxiliary prime intervals.
- Exact Möbius inclusion–exclusion.
- Euler-product estimates.
- Bonferroni truncations.
- Periodic residue sieves.
- Weighted quadratic sieves.
- Optimal Selberg weights.
- Interval-dependent matrix criteria.
- Combined integer upper bounds.

These methods provide alternative routes for certifying strictness in individual intervals or structured families.

They are not all claimed to improve the principal uniform analytic thresholds.

## 42. Primorial and Residue-Class Families

Let

$$
P(z)=\prod_{p\leq z}p.
$$

The publication investigates explicit families of starting points constructed using primorial multiples and residue-class restrictions.

The resulting criteria include:

- Full primorial multiples.
- Reduced primorial multiples.
- Prime-free translated intervals.
- Computable residue-class margins.
- Infinite families with logarithmic-scale lengths.
- Lower density estimates for successful starting points.

These constructions complement the general analytic and asymptotic results.

## 43. First-Moment and Density Results

The supporting analysis develops first-moment estimates for prime counts in translated intervals.

The resulting statements include:

- Density-one strictness for each fixed length.
- Vanishing exceptional proportions for suitable subpower lengths.
- Lower bounds for success proportions at fixed power lengths.
- Quantitative lower bounds for the proportion of starting points attaining a prescribed relative margin.

The principal simultaneous theorem strengthens the fixed-length viewpoint by controlling all eligible lengths together.

## 44. Computational Admissibility Search

The independent admissibility search through length 500 uses a recursive elimination procedure.

The principal steps are:

1. Represent the active offsets using bitsets.
2. Process primes in increasing order.
3. Identify residue classes omitted by the active set.
4. Branch over possible residue-class eliminations when required.
5. Discard branches that cannot improve the current maximum.
6. Stop imposing further conditions when the current prime exceeds the number of active offsets.
7. Record the maximum admissible cardinality.

The search preserves at least one maximal admissible configuration.

All subsets were additionally checked directly for lengths through 16.

An independent C++ implementation reproduced the distribution of admissibility margins.

## 45. Computational Certificates and Source Files

The accompanying research archive contains the source programs and supporting computational data described in the manuscript.

Documented files include:

| File | Purpose |
|---|---|
| `code/check_admissible.py` | Exhaustive admissibility search |
| `code/check_small_range.py` | Rational verification of the smaller finite region |
| `code/check_large_range.py` | Rational verification of the larger finite region |
| `code/compare_widths.py` | Comparison of minimal admissible widths with prime counts |
| `code/engelsma_widths.csv` | Bundled minimal-width input table |
| `split_bounds_501_532.csv` | Finite splitting certificate |
| `research_history/editorial_and_release_checks.tex` | Editorial and release-check documentation |

The original supplementary archive provides additional verification materials, saved outputs, and documentation.

## 46. Computational Reproducibility

The reproducibility framework is organized around several distinct tasks:

1. Reproduce the independent admissibility search through length 500.
2. Compare the results with the independent C++ implementation.
3. Verify the splitting bounds through length 532.
4. Reproduce the rational certificates for the finite strictness thresholds.
5. Inspect the provenance and checksum of the bundled minimal-width data.
6. Reproduce the comparison with Engelsma's reported widths.
7. Review the analytical hypotheses associated with each computational certificate.

The principal Python scripts may be inspected and executed from the extracted source archive using the instructions supplied with that archive.

Computational reproduction of a certificate is distinguished from independent verification of every inherited analytic theorem and external computational input.

## 47. Manuscript Organization

The main body of the publication contains six sections.

| Section | Subject |
|---|---|
| 1 | Introduction and principal results |
| 2 | Admissible configurations and short lengths |
| 3 | Moments and exceptional starting points |
| 4 | Explicit finite regions |
| 5 | Comparison with prior results |
| 6 | Conclusion and scope |

The manuscript is supplemented by five extensive appendices.

| Appendix | Subject |
|---|---|
| A | Prime-counting criteria and supporting results |
| B | Finite analytic estimates and endpoint certificates |
| C | Admissibility, arithmetic criteria, and finite searches |
| D | Moments, short intervals, and exceptional sets |
| E | Literature, concordance, and reproducibility |

## 48. Supporting Propositions

Appendix A contains 65 supporting propositions organized into several methodological groups.

| Proposition range | Research subject |
|---|---|
| A.1–A.20 | Explicit analytic prime-counting criteria |
| A.21–A.40 | Rounding, partial summation, and finite comparisons |
| A.41–A.55 | Arithmetic and sieve certificates |
| A.56–A.60 | Explicit arithmetic families |
| A.61–A.65 | First moments, densities, and quantitative margins |

These propositions document the analytical development, supporting inequalities, alternative sufficient conditions, and arithmetic constructions underlying the broader investigation.

Their inclusion does not imply that every supporting proposition constitutes an independently new result.

## 49. Relationship to OEIS

The research is relevant to several records in The On-Line Encyclopedia of Integer Sequences.

### OEIS A000720

[https://oeis.org/A000720](https://oeis.org/A000720)

The prime-counting function π(n), which is the fundamental arithmetic function investigated throughout this publication.

### OEIS A289827

[https://oeis.org/A289827](https://oeis.org/A289827)

A related sequence concerning equality in the second Hardy–Littlewood prime-counting inequality.

The finite strictness classification, admissible configurations, and exceptional starting-point results provide potential material for future mathematical contributions to related OEIS records.

These references identify related existing sequences. They do not imply that the results of this publication have already been submitted to or accepted by OEIS.

## 50. Research Contributions

The principal contributions presented in this publication are:

- A simultaneous density-one strictness theorem.
- A two-term asymptotic formula for exceptional starting points.
- Isolation of the dominant length-two equality mechanism.
- High-order logarithmic bounds for additional exceptional starting points.
- Separate quantitative estimates for genuine conjecture violations.
- Independent reproduction of finite admissibility data.
- Integration of minimal admissible widths with factorial-moment estimates.
- Explicit finite square-root and logarithmic square-root thresholds.
- Reproducible exact-arithmetic certificates.
- A systematic synthesis of analytical, combinatorial, and computational criteria.

The literature comparison identifies these specific formulations and thresholds as the principal contributions of the investigation.

Absolute priority is not asserted.

## 51. Scope and Mathematical Limitations

The following distinctions are essential.

- The unrestricted second Hardy–Littlewood conjecture remains unresolved by this work.
- Universal strictness is false because infinitely many length-two equalities exist.
- Density-one strictness does not imply strictness at every starting point.
- An exceptional-set upper bound does not establish the absence of violations.
- Admissible configurations do not automatically produce actual prime translates.
- Consequences relying on the prime-tuples conjecture are conditional.
- The larger finite analytic region depends on published finite-height zero verification.
- The explicit numerical thresholds are sufficient rather than proven optimal.
- The stronger exceptional-set exponents use externally reported exact minimal widths.
- Independent peer review and comprehensive verification of all inherited inputs remain separate tasks.

## 52. Open Problems and Future Directions

Possible directions for further investigation include:

1. Improving the explicit square-root coefficients.
2. Extending the finite upper endpoints.
3. Refining logarithmic square-root thresholds.
4. Independently extending admissibility computations.
5. Determining the sharpness of additional finite margins.
6. Investigating equality configurations beyond the independently certified range.
7. Strengthening exceptional-set estimates.
8. Studying the true variance of prime counts in smaller power-length intervals.
9. Developing new exact arithmetic certificates.
10. Investigating associated integer sequences and potential OEIS contributions.

These directions are prospective research objectives rather than established results of Version 1.

## 53. Research Materials

The publication directory is intended to contain:

- The complete 88-page research manuscript.
- The original Zenodo supplementary source archive.
- The revised LaTeX source.
- This README documentation.

The canonical publication and original supplementary materials are available through the permanent DOI:

**https://doi.org/10.5281/zenodo.24744616**

The Zenodo record should be used when citing this specific publication version.

## 54. Citation

Farhad Banazadeh. (2026). *The Second Hardy–Littlewood Conjecture: Strictness for Almost All Starting Points and in Explicit Finite Regions*. Version 1. Zenodo.

https://doi.org/10.5281/zenodo.24744616

### BibTeX

```bibtex
@misc{banazadeh2026secondhardylittlewoodv1,
  author = {Banazadeh, Farhad},
  title = {The Second Hardy--Littlewood Conjecture:
           Strictness for Almost All Starting Points
           and in Explicit Finite Regions},
  year = {2026},
  month = {November},
  version = {1},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.24744616},
  url = {https://doi.org/10.5281/zenodo.24744616}
}
```

## 55. Selected References

1. C. Axler, *Some results on a conjecture of Hardy and Littlewood*, 2019. [arXiv:1909.12625](https://arxiv.org/abs/1909.12625).

2. C. Axler, *Effective estimates for some functions defined over primes*, Integers 24 (2024), A34. [Article](https://math.colgate.edu/~integers/y34/y34.pdf).

3. J. Büthe, *An analytic method for bounding ψ(x)*, Mathematics of Computation 87 (2018), 1995–2009. [DOI](https://doi.org/10.1090/MCOM/3264).

4. B. Chahal, E. Elma, N. Fellini, A. Vatwani, and D. N. T. Vo, *On the second Hardy–Littlewood conjecture*, Acta Arithmetica 223 (2026), 185–196. [DOI](https://doi.org/10.4064/aa250808-4-11).

5. P. Dusart, *Sur la conjecture π(x+y) ≤ π(x)+π(y)*, Acta Arithmetica 102 (2002), 295–308. [DOI](https://doi.org/10.4064/aa102-4-1).

6. P. Dusart, *Explicit estimates of some functions over primes*, Ramanujan Journal 45 (2018), 227–251. [DOI](https://doi.org/10.1007/s11139-016-9839-4).

7. T. J. Engelsma, *Permissible patterns of primes*, 2009. [Working draft](https://www.opertech.com/primes/permissiblepatterns.pdf).

8. D. A. Goldston, J. Pintz, and C. Y. Yıldırım, *Primes in tuples I*, Annals of Mathematics 170 (2009), 819–862.

9. P. X. Gallagher, *On the distribution of primes in short intervals*, Mathematika 23 (1976), 4–9. [DOI](https://doi.org/10.1112/S0025579300016442).

10. L. Guth and J. Maynard, *New large value estimates for Dirichlet polynomials*, Annals of Mathematics 203 (2026), 623–675. [DOI](https://doi.org/10.4007/annals.2026.203.2.6).

11. D. Hensley and I. Richards, research on admissible prime configurations and the second Hardy–Littlewood conjecture.

12. D. R. Johnston, explicit prime-counting and Chebyshev-function estimates based on finite-height verification of the Riemann hypothesis.

13. D. J. Platt and T. S. Trudgian, finite-height verification of the Riemann hypothesis.

The complete bibliography and detailed source concordance are provided in the manuscript.

## 56. Related Research Repositories

- [Number-Theoretic Inequalities](https://github.com/FarhadBanazadeh/number-theoretic-inequalities)
- [Prime Number Theory](https://github.com/FarhadBanazadeh/prime-number-theory)
- [OEIS Contributions](https://github.com/FarhadBanazadeh/oeis-contributions)
- [Modular Arithmetic](https://github.com/FarhadBanazadeh/modular-arithmetic)
- [Divisibility and Factorization](https://github.com/FarhadBanazadeh/divisibility-and-factorization)
- [Diophantine Equations](https://github.com/FarhadBanazadeh/diophantine-equations)
- [Collatz and Collatz-Type Maps](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps)

## 57. Author and Research Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

- ORCID: https://orcid.org/0009-0004-7023-0298
- GitHub: https://github.com/FarhadBanazadeh
- DataCite Commons: https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- OEIS: https://oeis.org/wiki/User:Farhad_Banazadeh
- Publication DOI: https://doi.org/10.5281/zenodo.24744616

## 58. Acknowledgments

As acknowledged in the manuscript, AI tools assisted with drafting and computational checks.

The publication documents the mathematical arguments, computational methods, inherited estimates, and verification materials for further independent examination.

## 59. Keywords

Second Hardy–Littlewood conjecture, prime-counting function, prime-counting inequalities, strict subadditivity, prime numbers, analytic number theory, exceptional starting points, exceptional sets, natural density, simultaneous strictness, admissible configurations, admissible prime tuples, minimal admissible widths, prime gaps, short intervals, factorial moments, Selberg sieve, upper-bound sieve, Chebyshev functions, logarithmic integral, primorials, residue classes, explicit estimates, exact arithmetic, rational interval certificates, computational number theory, Riemann hypothesis, finite-height verification, Guth–Maynard estimates, OEIS A000720, OEIS A289827, mathematical reproducibility.

---

**Version 1 — November 29, 2026**

**Farhad Banazadeh**

**DOI: 10.5281/zenodo.24744616**
