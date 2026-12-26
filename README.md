# A sharp criterion for positive time constants at the marginal long-range exponent

**Proposed solution of [PC-12910](https://openrsi.foundation/openrsi-physics/#commons/p/PC-12910).** For the nonincreasing rates $r(t)=t^{-(2d+1)} L(t)$ in the question, with $L>0$ slowly varying, the sharp condition for a strictly positive directional time constant is
$$
 \boxed{\displaystyle \int_1^\infty L(t)^{2/(d+1)}\,\frac{dt}{t}<\infty .}
$$
This holds in every dimension $d\ge1$. We also obtain the growth order when the integral diverges, including the pure power in [Chatterjee and Dey, question (d) on page 12](https://arxiv.org/pdf/1309.5757#page=12).

## Quantitative theorem

Put independent exponential times of rate $r(|u-v|_1)$ on the unordered pairs of distinct lattice sites. Let $T(x,y)$ be the infimum of total times over finite connecting paths. Write $|\cdot|$ for **Euclidean** distance in the geometric comparisons. The rate norm remains $\ell_1$. Put
$$
 p=\frac2{d+1},\qquad S(n)=1+\sum_{j\ge0:\ 2^j\le n} L(2^j)^p,\qquad
 g(n)=n S(n)^{-1/p}.
$$
There exist constants $0<c<C<\infty$ depending only on the law and dimension such that with probability tending to one as real $n\to\infty$,
$$
 \inf_{|x|\ge n} T(0,x)\ge c\,g(n),
 \qquad
 \max_{|x|\le n} T(0,x)\le C\,g(n).
$$
The second bound holds even restricting the walks to the Euclidean ball of radius $2n$. In particular these are two-sided order bounds at prescribed points at distance $n$. For $d=1$ the [one-dimensional supplement](marginal/README.md) determines the leading constant in the sublinear regime. At rate $j^{-3}$ the time is asymptotic to $2n/\log n$ in probability. It has a one-stable limit on scale $2n/\log^2 n$ about the specified cutoff center. The supplement also treats deviations, moments and the adjacent Gaussian transition. The sublinear leading constant in higher dimensions is left open.

For each nonzero lattice vector $v$, Kingman's theorem gives the deterministic limit $\mu(v)=\lim_{k\to\infty}T(0,kv)/k$ as in the question. The environment is ergodic under translation by $v$ and a coordinate path has finite mean cost. Applying the estimates at $n=k|v|$ proves that all these constants are positive if $S$ stays bounded, and all are zero otherwise. On $[2^j,2^{j+1}]$, $L(t)$ is comparable to $L(2^j)$ by monotonicity of $r$ and the ratio $L(2^{j+1})/L(2^j)\to1$. This gives the displayed integral criterion.

## Comparison with the conjectures

[Chatterjee and Dey, after Theorem 1.7](https://arxiv.org/pdf/1309.5757#page=9) proposed one necessary and one sufficient condition. Both implications hold.

* Their necessary condition is $\int_1^\infty L(t)\,dt/t<\infty$. Convergence of the sharp integral implies this since $p\le1$ and the dyadic values of $L$ must then tend to zero.
* Their sufficient condition is equivalent to $\int_1^\infty L(t)^{1/d}\,dt/t<\infty$. Indeed $\int_t^\infty x^d r(x)\,dx\asymp t^{-d}L(t)$ for large $t$. Use the first interval $[t,2t]$ for the lower bound and sum over doublings for the upper bound, since $L(2x)/L(x)\to1$. Now $1/d\le p$.

In dimension one all three conditions coincide. In higher dimensions each proposed implication is strict. For example let $L(t)=(\log(t+1))^{-a}$ with $a\ge0$, and put $a_*=(d+1)/2$. The theorem gives the following orders with high probability.

| Logarithmic exponent | Time to a prescribed point at distance $n$ | Time constant |
|---|---|---|
| $0\le a<a_*$ | $n/(\log n)^{a_*-a}$ | zero |
| $a=a_*$ | $n/(\log\log n)^{a_*}$ | zero |
| $a>a_*$ | $n$ | positive |

Thus in the gap $1<a\le d$ the transition occurs at $a_*$, with zero time constant at equality. For $L=1$ the power of the logarithmic speedup is exactly $(d+1)/2$.

## Proof and reproducibility

* [Lower bound](lower.md). Give every sufficiently fast edge free passage. Sum the resulting possible jump lists by inserting successively one length band into the gaps of the longer jumps. At scale $R$, an ellipsoid volume estimate and a square root of the conditional sum control the cost of this insertion. The fractional powers keep the factors for different scales from accumulating exponentially.
* [Upper bound](upper.md). In a block of length $H$, an edge of length comparable to $R$ can save order $R$ even at transverse distance of order $\sqrt{HR}$ from the straight path. Use this geometry repeatedly with independent length bands. The proof controls additive errors, the number of blocks and the spatial extent of the construction. A final subdivision gives the simultaneous bound over the whole ball.
* [Subsequential profiles](profiles.md) prove concentration around deterministic norms along further subsequences. [Planar components](components.md) applies this and the growth bounds at $d=2$, $L=1$ to the critical case of PC-12915. A single component contains all but a vanishing fraction of the volume, while the number of components of size at least $m$ diverges in probability for growing $m=o(t^2)$.
* [Research record](log.md). Source checks, development and audit notes are included. Both bounds are analytic and require no simulation or machine milestone.

## Credit and license

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. The original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited works retain their respective licenses.
