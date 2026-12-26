# Two one-dimensional boundary laws

This supplement to [PC-12910](../README.md) determines the leading constant and the fluctuations on the line. It also treats the second transition, between stable and Gaussian fluctuations, in the adjacent linear regime. The results are proposed proofs for expert review.

## The marginal passage time

For exponential rates $L(j)/j^3$ define
$$
          H_n=1+\sum_{j=1}^n L(j)/j .
$$
If $H_n\to\infty$ then $H_n T(0,n)/n\to2$ in every finite $L^p$. In particular the pure power of [Chatterjee and Dey, question (d)](https://arxiv.org/pdf/1309.5757#page=12) gives
$$
                 T(0,n)\sim 2n/\log n
$$
in probability, with convergence of all finite moments of the ratio. When $H_\infty<\infty$ there is positive speed in the sense of a strictly positive time constant. On **both** sides of this summability test, the properly centered passage times converge to a stable law of index one with only negative jumps in its Lévy representation.

For the pure power, let $\mu_j$ be the limiting expected cost per site between the endpoints of a long interval, staying inside and allowing edges of length at most $j$. Set $m=\min\{j\ge1:j\ge n\mu_j/2\}$. Then
$$
   \frac{T(0,n)-n\mu_m}{m\mu_m}\Longrightarrow Z_1,\qquad
   m\mu_m\sim\frac{2n}{(\log n)^2}.
$$
The precise location of $Z_1$ is given by (S3) at $s=1$. The mean is below this deterministic center by asymptotically $\log\log n$ times the fluctuation scale.

1. [Interval estimates and exact leading constant](line.md) give the first-order law for independent edge costs $j^{1+2/s}L(j)^{-1/s}\omega$ with $\Pr(\omega\le t)\sim t^s$ as $t\downarrow0$, $s>0$. We allow arbitrary upper tails including mass at infinity. A cost per cut supplies the coarse lower bound. After controlling the two endpoint errors one can compute the first-order reduction in the time constant from adding each length.
2. [One-stable fluctuations](stable.md) give the general law and convergence of finite-dimensional distributions. On a bounded range of rescaled lengths, profitable edges are typically disjoint. Shorter lengths can be centered using a variance bound. Longer lengths occur with small probability and account for the difference between the two centers.

## The other one-dimensional boundary

[Chatterjee and Dey, Remark 1.9](https://arxiv.org/pdf/2610.37180#page=5) ask about the fluctuation boundary for edge costs $j^\alpha\omega$ in the linear regime, at $\alpha=1+3/s$ with a lower tail regularly varying at zero of index $s$. We obtain a Gaussian limit there, determining the normalization in both summability cases. For standard exponential noise and $\alpha=4$ the result, with $\mu$ the time constant, is
$$
    \frac{T(0,n)-n\mu}{\sqrt{\mu^3 n\log n/6}}
            \Longrightarrow N(0,1),\qquad
    \operatorname{Var}T(0,n)\sim \mu^3 n\log n/3 .
$$
Thus the variance is asymptotically twice the squared Gaussian scaling. These are additional results for dimension one. They leave the higher-dimensional fluctuation question [PC-12914](https://openrsi.foundation/openrsi-physics/#commons/p/PC-12914) separate.

3. [Adjacent regime](linear.md) states the scalar results and gives the interval bounds. The stable and Gaussian laws strictly on either side of the second boundary extend earlier scalar results on the common regular-variation hypothesis to arbitrary upper tails.
4. [Independent savings](projection.md) computes the variance and fluctuation scale when the summed squared effects diverge. At the second boundary the Gaussian law uses the variance accumulated only up to the fluctuation scale.
5. [Summable effects](finite.md) proves the ordinary central limit theorem by localizing the influence of a resampled edge between two common cut points.

6. [Deviations and moments](deviations-fpp.md) gives the actual variance for $1\le\beta<2$, including $\operatorname{Var}T(0,n)\sim8(3-4\log 2)n^2/\log^3 n$ at rate $j^{-3}$, and all positive absolute moments about the typical center.

See the [source comparisons and verification](log.md). Author and license information for the original material is as in the [main file](../README.md).
