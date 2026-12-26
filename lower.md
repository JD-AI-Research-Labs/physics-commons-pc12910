# Lower bound by summing paths one length band at a time

Write $|\cdot|$ for the Euclidean norm. Rates remain $r(|u-v|_1)$. Put
$$
 p=\frac2{d+1},\qquad L_j=L(2^j),\qquad
 S(x)=1+\sum_{j\ge0:\ 2^j\le x} L_j^p .
$$
We will show that for suitable $c>0$ the probability of reaching Euclidean distance $n$ from zero by time $c n S(n)^{-1/p}$ tends to zero.

## 1. A weighted sum for shortcuts

Fix $J\ge1$ and a small $b>0$. Ignore edges of Euclidean length at least $2^J$ for now. Call an edge **fast** if its time is below $b$ times its Euclidean length. In band $j$, meaning lengths in $[R,2R)$ with $R=2^j$, the sum of the probabilities of fast edges leaving any given vertex is at most
$$
 C b L_j R^{-d}. \tag{1}
$$
Indeed $|e|_1\ge R$, so each probability is at most $2bR r(R)$ by monotonicity of the rates. There are at most $C R^d$ choices.

For lattice sites $x,y$ consider all finite ordered lists $\pi$ of oriented fast edges in bands $j,\ldots,J-1$, with **distinct underlying unordered edges**. Allow the empty list. Write $N(\pi)$ for the number of edges. Let $\ell(\pi)$ be the sum of Euclidean distances across the gaps, from $x$ to the first tail, between consecutive heads and tails, and from the last head to $y$. For the empty list it is $|x-y|$. Define the nonnegative random sum
$$
 Z_j(x,y;\beta)=\sum_\pi 2^{N(\pi)}e^{-\beta\ell(\pi)}.
$$
Only the indicators of fast edges occur in it. A simple path from $x$ to $y$ in these bands gives such a list by keeping its fast edges. Its cost is at least $b\ell(\pi)$, by the triangle inequality along the intervening portions.

For $1/(2R)\le\beta\le1/R$, any unit vector $u$, and $0<h\le1/2$, we use
$$
 \sum_{z\in\mathbb Z^d}
 e^{-\beta(|z|-(1-h)u\cdot z)}
 \le C R^d h^{-(d+1)/2}. \tag{2}
$$
The sum is at most a constant times the integral over $\mathbb R^d$ by comparison on unit cubes, since the exponent has Lipschitz constant at most two. The function $|z|-(1-h)u\cdot z$ is positive off zero and homogeneous. Its unit sublevel set is an ellipsoid. With $t=u\cdot z$ and $z_\perp=z-tu$, writing $q=1-h$, it is
$$
 (1-q^2)\big(t-q/(1-q^2)\big)^2+|z_\perp|^2
 \le 1/(1-q^2).
$$
This follows by squaring $|z|\le1+qt$, with the right side nonnegative throughout the ellipsoid. Its volume is of order $h^{-(d+1)/2}$ also in dimension one. Integrating the exponential by sublevel sets proves (2).

## 2. Inserting a band

In a prescribed gap from $x'$ to $y'$, sum over ordered insertions of distinct fast edges of the single band $j$. For insertions of length $m$ the expected total weight, counting the factor $2^m$ and the new gap penalty, is at most
$$
 e^{-\beta(1-h)|y'-x'|}
 \left(C b L_j h^{-1/p}\right)^m. \tag{3}
$$
Choose $u$ along $y'-x'$, arbitrary at coincidence. Denote by $g$ the oriented gap vectors and by $e$ the oriented inserted edge vectors. Then
$$
 e^{-\beta\sum_g |g|}
 =e^{-\beta(1-h)|y'-x'|}
  \prod_g e^{-\beta(|g|-(1-h)u\cdot g)}
  \prod_e e^{\beta(1-h)u\cdot e}.
$$
Each edge factor is at most $\exp(2)$ by the band width. The last gap factor is at most one. For a fixed admissible list independence gives the product of the fast-edge probabilities. In the numerical sum of these products drop the distinctness restriction, and sum successively a gap and an outgoing edge using (2) and (1). This proves (3).

Choose a fixed large $A$ so that for
$$
 h_j=A (b L_j)^p
$$
the factor in parentheses in (3) is at most $1/2$. Suppose $\sum_{j<J}h_j\le1/2$. Set $\beta_0=1$, $\beta_{j+1}=\beta_j(1-h_j)/2$. Then $2^{-j-1}\le\beta_j\le 2^{-j}$ by the product bound, as required in (2).

Condition on the indicators in all larger bands through $J-1$, denoting this information by $\mathcal F_{j+1}$. Each list decomposes uniquely into its ordered list of larger edges and the insertions in its gaps. For insertions in different gaps the original list uses distinct edges globally, so the expected weight again factors for any specified choices. Drop distinctness across gaps **after** taking these products. Summing (3) gives a factor at most two per gap times its new penalty, and there are $N+1$ gaps for a larger list with $N$ edges. Thus, suppressing $x,y$,
$$
 \mathbb E[Z_j(\beta_j)\mid\mathcal F_{j+1}]
 \le 2\sum_{\pi\text{ in larger bands}}
          4^{N(\pi)} e^{-2\beta_{j+1}\ell(\pi)}.
$$
Taking a square root and using $\sqrt{\sum a_i}\le\sum\sqrt{a_i}$ yields
$$
 \mathbb E[Z_j(\beta_j)\mid\mathcal F_{j+1}]^{1/2}
 \le \sqrt2\, Z_{j+1}(\beta_{j+1}). \tag{4}
$$
This explains the choice of the factor $2^N$. All sums are nonnegative, so the comparisons hold also by increasing finite truncations.

Put $a_j=2^{j-J}$. Conditional Jensen and (4) give
$$
 \mathbb E Z_j(\beta_j)^{a_j}\le
 2^{a_j}\mathbb E Z_{j+1}(\beta_{j+1})^{a_{j+1}}.
$$
At $J$ only the empty list remains. Iterating and using $\sum_{j<J}a_j<1$ proves
$$
 \mathbb E Z_0(1)^{2^{-J}}
 \le 2 e^{-|x-y|/(2\cdot 2^J)} . \tag{5}
$$
The bound can equally be read as a backwards induction of finite fractional moments. It controls arbitrary adaptive choices of the path.

## 3. Exiting a large ball

Set $b=b_0 S(n)^{-1/p}$ with $b_0>0$ small enough that $A b_0^p\le 1/2$. Fix a large constant $M$ and put $J=\lfloor\log_2(n/M)\rfloor$. For large $n$ we have $J\ge1$ and the required bound on $\sum_{j<J}h_j$ holds.

The probability that an edge of length at least $2^J$ touching the Euclidean radius-$n$ ball has cost at most $bn$ is bounded by
$$
 C n^{d+1}b\sum_{j\ge J}2^{-j(d+1)} L_j
 \le C M^{d+1} b L_J=o(1)
 \tag{6}
$$
for each fixed $M$. Indeed the first inequality is a rate sum over the possible starting sites and dyadic bands. For the second, $L_{j+1}/L_j\to1$ gives a geometric majorant. Finally $L_J^p/S(n)\to0$ since for each fixed $k$ the last $k$ terms through $J$ are asymptotic to $L_J^p$ individually, and $k$ can be arbitrarily large.

Suppose a path reaches distance at least $n$ at cost at most $bn/8$. Stop at first exit and erase loops. Outside the event in (6) it uses only the bands below $J$, and its endpoint lies at distance between $n$ and $2n$. Take a deterministic lattice net of this annulus with covering radius $n/8$, cardinality bounded in terms of $d$ alone and all centers at distance at least $3n/4$ from zero. For instance scale a finite $1/16$-net on the unit annulus by $n$ and round. Retain the fast edges of the path and measure the final gap to a covering center $y$. This increases total gap length by at most $n/8$, so $\ell(\pi)\le n/4$ for the pair $0,y$.

Such a list gives $Z_0(0,y;1)\ge e^{-n/4}$. By (5) and Markov's inequality its probability at a given center is at most
$$
 2\exp\left((n/4-|y|/2)/2^J\right)\le 2e^{-M/8}.
$$
Sum over the bounded net, take the upper limit in $n$ and then let $M\to\infty$. This proves the claimed lower bound, reducing the constant once if an infimum over paths is used.
