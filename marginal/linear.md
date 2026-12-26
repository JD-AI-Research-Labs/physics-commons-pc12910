# The adjacent linear regime and its fluctuation boundary

This extension of the [interval method](line.md) concerns the **other** one-dimensional boundary. It answers the question in [Chatterjee and Dey, Remark 1.9](https://arxiv.org/pdf/2610.37180#page=5) for regularly varying lower tails. The main new issue is that the true variance and the Gaussian normalization can have different leading terms.

## 1. Model and results

Keep the independent positive noises, allowing infinite values. Here assume $F(t)=\Pr(\omega\le t)$ is regularly varying at zero with index $s>0$. Use
$$
     \tau_e=j^\alpha L(j)^{-1/s}\omega_e,\qquad
     \beta=s(\alpha-1)-1>1 ,
$$
for length $j$. Thus the index in this file is above the index one of [the marginal law](stable.md). Put
$$
 v_j=j^{1-\alpha} L(j)^{1/s},\qquad
 b_j=j^{1+\beta} F(v_j),\qquad
 H_m=1+\sum_{1\le j\le m}j^{1-\beta} b_j .
$$
Here $L$ is positive, measurable and slowly varying, and $b_j$ is slowly varying by uniform convergence. In particular with $L=1$ and $F(t)=t^s\lambda(t)$ at small $t$, one has $b_j=\lambda(j^{1-\alpha})$ for large $j$. The time constant $\mu$ is positive and finite. Write $T_n=T(0,n)$ and
$$
                 K=\frac{2\mu^{s+2}}{(s+1)(s+2)}.
$$

* **At $\beta=2$ with $H_\infty=\infty$**, let $m=m(n)$ be the first integer $m\ge1$ with $m^2\ge n H_m$. Then
$$
    \frac{T_n-\mu n}{\sqrt K\,m}\ \Longrightarrow\ N(0,1),
    \qquad \operatorname{Var}T_n\sim K n H_n ,
    \qquad m^2\sim n H_m .                                        \tag{G1}
$$
In particular for exponential noise, $\alpha=4$ and $L=1$, the squared normalizer is asymptotic to $\mu^3 n\log n/6$ and the variance to $\mu^3 n\log n/3$.
* **When $H_\infty<\infty$**, including the other possibility at $\beta=2$ and all $\beta>2$, there is a constant $\sigma^2\in(0,\infty)$ with
$$
    \frac{T_n-\mu n}{\sqrt n}\ \Longrightarrow\ N(0,\sigma^2),
    \qquad \operatorname{Var}T_n\sim \sigma^2 n .                 \tag{G2}
$$
* **For $1<\beta<2$**, let $m$ be the first positive integer with $m^\beta\ge n b_m$. Then
$$
             \frac{T_n-\mu n}{m}\ \Longrightarrow\ Z_\beta ,     \tag{G3}
$$
where $Z_\beta$ is a mean zero stable variable whose Lévy measure charges only negative jumps, with mass $\mu^{s+\beta}\mathrm B(s+1,\beta)x^{-\beta}$ below $-x$ for $x>0$. Here $\mathrm B$ is the beta function.

All three laws also hold with centering by $E T_n$. For $L=1$ the open ranges in (G2)–(G3) agree with [Theorems 1.3 and 1.7 of the cited paper](https://arxiv.org/pdf/2610.37180#page=3) on the common assumptions. Theorem 1.3 uses only a logarithmic lower-tail exponent, Theorem 1.7 uses regular variation, and both assume a finite positive moment and finite noises. Our scalar results allow arbitrary upper tails and the extra slowly varying length factor. We make no functional convergence claim here.

## 2. Interval estimates in this regime

Use $D_m,\mu_m$, the auxiliary steps, reserve, and starred replacements from [the interval estimates, §2](line.md), with the new deterministic time factors. As before all auxiliary charges have every finite moment. Denote the cost distribution at length $j$ by $F_j$. Uniformly for $t$ in compact subsets of $(0,\infty)$,
$$
  F_j(jt)\sim t^s b_j j^{-\beta-1},
 \qquad F_j(jt)\le C(1+t^{s+1})b_j j^{-\beta-1}\quad(t\ge0).     \tag{G4}
$$
This follows from Potter bounds for $F$ at zero, using monotonicity below $t=1$. When $t v_j$ exceeds a fixed small constant the right side is bounded below by a positive constant since $F(v_j)/v_j^{s+1}\to\infty$. The finitely many remaining small lengths cost only a constant.

The unit-step path has norm at most $C_P l$ in every fixed $L^P$, $P\ge1$, for length $l$, including after starring one auxiliary family. This replaces (L5). For a positive lower bound on all $\mu_m$, put the cut values of §2 of the interval estimates on the whole line, with the infimum over **all** lengths. Since $\sum_j j F_j(cj)\to0$ as $c\downarrow0$ by (G4) and dominated convergence, their common mean is bounded below. Hence $\mu_m\downarrow\mu>0$.

For an edge of length $j\ge2$ write $R_e=D_{j-1}(x,x+j)$ and keep the eligibility test $\tau_e\le R_e$. For each $p=0,1,2$ and any relevant interval detour $U$ across a subinterval of the edge as in (L6), including $R_e$ itself,
$$
          E[U^p\mathbf{1}_{\{\tau_e\le R_e\}}]\le C j^{p-\beta-1}b_j .
                                                                    \tag{G5}
$$
Apply (G4) with the starred dominating costs and the unit-step moment bounds. At a cut point $z$ let $B_m(z)$ now denote **twice the maximum** of the terms in the previous cut sum, with zero for the empty maximum. The two deterministic splitting estimates in [§§3 and 5](line.md) still hold since at most two strict crossings contribute per point. We have
$$
    E B_m(z)\le C H_m,\qquad
    E B_m(z)^2\le C J_m,\qquad
    J_m=1+\sum_{j\le m}j^{2-\beta}b_j .                           \tag{G6}
$$
Indeed bound each power of the maximum by the sum of those powers and count at most $j$ edges of length $j$ strictly crossing $z$.

Applying the proofs of (L7), (L8), and the replacement inequality (L10) with (G5) gives
$$
 \begin{aligned}
  0\le E D_m(0,l)-l\mu_m&\le C H_m,\qquad
  \operatorname{Var}D_m(0,l)\le C l H_m,\\
  0\le\mu_m-\mu &\le C\sum_{j>m}j^{-\beta} b_j
                    \le C m^{1-\beta} b_m .
 \end{aligned}\tag{G7}
$$
For the variance the replacement charge squared is $O(j^{1-\beta}b_j)$ per original edge in expectation. Changes of auxiliary steps still cost $O(l)$ in the sum of squares. In particular $R_e/j\to\mu$ in probability for any choice of one length-$j$ edge at a deterministic position, and in all finite moments by the unit-step bound. Indeed $H_j=o(j)$.

Removing interval constraints gives
$$
  0\le E[D_n(0,n)-T_n]\le C H_n,\qquad
  E[(D_n(0,n)-T_n)^2]\le C J_n .                                 \tag{G8}
$$
For edges of length at most $n$ use (L13) and (G6). Longer edges meeting $[0,n]$ and cheaper than $D_n(0,n)$ cost at most
$$
      \sum_{j>n}(n+j+1) E[(D_n^*(0,n))^p F_j(D_n^*(0,n))]
                     \le C n^{p+1-\beta} b_n,\quad p=1,2 ,
$$
by (G4), with the appropriate starred family for each edge. These bounds are absorbed by the last multiplicative interval in $H_n$ and $J_n$, respectively. The same comparison proves
$$
 \begin{aligned}
   |E T_n-n\mu|&\le C H_n,\\
   E[D_m(0,n)-T_n]&\le C(H_n+n m^{1-\beta}b_m)\quad(1\le m\le n).

 \end{aligned}\tag{G9}
$$
For the second inequality use (G7) and the first assertion. In particular $\mu$ is the usual time constant by subadditivity and stationarity.

For $H_\infty=\infty$ continue to [the independent-edge approximation](projection.md). The [finite variance case](finite.md) uses local cuts instead.
