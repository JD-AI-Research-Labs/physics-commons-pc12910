# Subsequential shape at the marginal exponent

We continue with the notation of the [growth estimates](README.md). For every sequence $n\to\infty$ there is a deterministic subsequence and a deterministic norm $\nu$ on $\mathbb R^d$ such that
$$
 D_n(x,y)=\frac{T(\lfloor nx\rfloor,\lfloor ny\rfloor)}{g(n)}
 \ \longrightarrow\ \nu(y-x)
 \tag{13}
$$
locally uniformly in probability along the subsequence. The norm is invariant under coordinate permutations and sign changes and obeys $c|z|\le\nu(z)\le C|z|$ with fixed constants. We do not prove that the norm is the same on every subsequence.

We use $g(c_0 n)/g(n)\to c_0$ for fixed $c_0>0$, also with bounded rounding of the argument. Indeed $S(c_0 n)$ differs from $S(n)$ by only boundedly many dyadic terms of relative order $o(1)$ as in [the proof of (6)](lower.md). In particular $g(n)\to\infty$ by (12). Passage times are attained almost surely. The total rate from a vertex is finite by dyadic summation, since $L_{j+1}/L_j\to1$. If that rate is $\Lambda$, the expected number of simple paths of $k$ edges from a specified vertex and time below $t$ is at most $(\Lambda t)^k/k!$, by integration over the time simplex. Summing this bound excludes infinitely many competing simple paths below a fixed cost. There are almost surely no ties by continuity and countability.

## 1. Short distances and large jumps

In a fixed compact box, [the construction in (8)–(12)](upper.md) gives
$$
 \|D_n(x,y)\|_P\le C (|x-y|+1/n)^{1/2},\qquad P>2d,
$$
by the bound on prescribed pairs, enlarging the constant in (12) for fixed larger boxes. It follows that
$$
 \lim_{h\downarrow0}\limsup_{n\to\infty}
 \mathbb E\sup_{\substack{x,y\ \mathrm{in\ the\ box}\\ |x-y|\le h}}
 D_n(x,y)=0 . \tag{14}
$$
Indeed use the dyadic subdivision and representatives of §5 of that construction for the grid points in a slightly larger rescaled box. At level $i$ the maximum parent-child distance in $D_n$ has mean at most $C 2^{-i/2}2^{di/P}$ down to cells smaller than $1/n$. At level $I$ with cell side comparable to $h$, also include links between representatives of all cell pairs at most a fixed number of cells apart, enough to connect the rounded endpoints of each short pair for $1/n<h$. There are $O(2^{dI})$ such links with the same bound on their maximum. The triangle inequality and summation over $i\ge I$ give (14).

Fix distinct $x,y$. The geodesic between the corresponding lattice sites stays within distance $Kn$ of the start with probability tending to one for sufficiently large fixed $K$. This follows from the upper bound on its cost and the simultaneous lower exit bound at radius $Kn$. For every fixed $\delta>0$, with probability tending to one every step of this geodesic has Euclidean length below $\delta n$. Indeed the probability of any edge of length at least $\delta n$ incident to this box and of time at most $C_{x,y}g(n)$ is $o(1)$ by the rate sum in (6), with constants adjusted. Every geodesic edge has time equal to the passage time between its own endpoints. Thus by (14) the largest edge time on this geodesic divided by $g(n)$ tends to zero in probability.

## 2. Vanishing fluctuations

For fixed endpoints and time $T$ of the geodesic $\Gamma$ we have
$$
 \operatorname{Var} T\le C\,\mathbb E\sum_{e\in\Gamma}\tau_e^2 . \tag{15}
$$
Here is a direct proof. First restrict to a finite box. The variance of a function of independent variables is bounded by the sum of its expected conditional variances when all variables but one are fixed, by martingale differences and conditional Jensen. Given all other times, $T$ is the minimum of a constant and another constant plus the exponential time $\tau_e$. The second expression wins for $\tau_e<b$ at some threshold $b$, possibly zero or infinite. Its contribution to the conditional variance bound is at most $C\mathbb E[\tau_e^2\mathbf1_{\{\tau_e<b\}}]$ at the given threshold. Indeed if the rate times $b$ is at most one, bound variance by $\mathbb E[(b-\tau_e)^2\mathbf1_{\{\tau_e<b\}}]$ and compare the density on this interval to a constant within a factor $\exp(1)$. Otherwise bound by $\mathbb E\tau_e^2$, which is within a fixed factor of the indicated truncated moment. The case where the edge never wins is immediate. Summing proves (15). Increasing boxes eventually contain the full geodesic, and both its time squared and the sum of squared edge times are dominated by the squared cost of a fixed coordinate path. This passes (15) to the infinite lattice.

The right side of (15) is bounded by $C$ times the expected product of the total time and the maximum time on the geodesic. After division by $g(n)^2$ that product tends to zero in probability by §1, and is uniformly integrable by the $P$th moment bound since $P>2$. Thus $\operatorname{Var} D_n(x,y)\to0$.

## 3. Identifying the profiles

Given any diverging sequence, take a subsequence on which the expectations converge at all rational pairs by boundedness and diagonal selection. By (14) and the triangle inequality the convergence extends locally uniformly to a continuous deterministic limit. Vanishing variance on finite nets and (14) then give locally uniform convergence in probability of the random fields to this limit. Translation invariance and lattice symmetries imply that the limit has the form $\nu(y-x)$ with the indicated symmetries, since changing endpoints by bounded lattice rounding errors is negligible. The main growth bounds and regular variation of $g$ give $c|z|\le\nu(z)\le C|z|$. In particular the limit is a metric. The triangle inequality gives subadditivity of $\nu$.

For any $x\ne0$ and positive integer $m$ there exist $m$ vectors $v_i$ summing to $x$ with $\nu(v_i)=\nu(x)/m$. In fact, divide the lattice geodesic into $m$ successive portions at the first times reaching the corresponding fractions of the total cost. The rounding errors are bounded by the maximum edge time, negligible on the rescaled level by §1. The cut points are in a fixed rescaled box with high probability. Take realizations on which the uniform metric errors there and relative time errors tend to zero, and take a converging subsequence of cut points by compactness. Every portion is minimizing, giving the asserted increments.

To see homogeneity, fix $0\le t\le1$ and independently keep each $v_i$ with probability $t$. The random sum has mean $t x$ and variance in Euclidean squared distance at most $\sum_i |v_i|^2=O_x(1/m)$. Its expected $\nu$ value is at most $t\nu(x)$ by subadditivity. Since $\nu$ is Lipschitz, sending $m\to\infty$ gives $\nu(tx)\le t\nu(x)$. Applying this also with $1-t$ and using subadditivity at $x$ forces equality. Symmetry and rescaling now give full norm homogeneity. This proves (13).
