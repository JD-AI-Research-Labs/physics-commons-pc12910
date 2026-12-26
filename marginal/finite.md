# Summable squared edge effects

We prove [the remaining Gaussian law (G2)](linear.md) under $H_\infty<\infty$. The normalization is $\sqrt n$ in this case. This proof uses a qualitative localization of the change in the interval passage time upon resampling one edge. No rate of convergence to local dependence is needed.

Write $D(I)=D_{|v-u|}(u,v)$ for an interval $I=[u,v]$ of positive integer length. Thus all original edges inside the interval are allowed, together with the auxiliary unit steps from [the interval estimates](line.md) when needed. The only other coordinates it reads are edges in tests for those steps. Every edge it reads has its left vertex in $I$. If two intervals have disjoint vertex sets their interval costs are independent.

## 1. Cuts forcing passage through a point

For every integer $z$ there is an event of positive probability on which, for every sufficiently large interval containing $z$ sufficiently deep inside, every optimal path for $D(I)$ passes through $z$. More precisely both distances from $z$ to the endpoints must exceed some finite random bound. The same property holds for optimal paths between arbitrary vertices on opposite sides within such an interval.

To construct this event, on each of the two closed half-lines at $z$ provide finite unit routes using original edges of lengths $r^2,r^2-1$ with $r\ge2$ as in [§2](line.md), pointing the tests away from $z$. On the right these connect $i,i+1$ through $i+r^2$, on the left through $i+1-r^2$. This construction works also when no auxiliary steps are included in $D$. It uses no original unit costs and no edges strictly crossing $z$. On each side the route charges have finite mean and are stationary in law along the half-line, as restrictions of the corresponding translation-covariant construction on the whole line. Almost surely each initial segment of length $k$ out of $z$ has total charge at most $C k$ for a finite random $C$, by the ergodic theorem. Take a large **fixed** $C$ for which these simultaneous bounds have positive probability.

For each unit segment we may also use its actual unit edge if cheaper. Conditional on the two half-lines, require every strict crossing $(x,y)$, $x<z<y$, to cost more than the sum of these cheaper charges from $x$ to $z$ to $y$. This requirement has positive probability on a positive-probability event. For all sufficiently large crossing lengths $j$ the thresholds are at most $C j$ and the sum of failure probabilities is bounded by the tail of $\sum_j j F_j(Cj)<\infty$. Take the length threshold so this tail is below $1/2$. For the finitely many shorter crossings require all nearby original unit edges to have sufficiently small costs, which has positive probability independently of the original route tests. Each short crossing then has positive chance of exceeding its threshold. Crossing edges are conditionally independent. This constructs a stationary family of events of positive probability on the full product space.

To pass to finite intervals, at a fixed $z$ only finitely many strict crossings almost surely can be used in **any** interval optimum. Indeed an edge of length $j$ must beat or tie the internal unit-step path. By the starred comparison in (G5) the sum of probabilities over strict crossings is at most $C\sum_j j^{-\beta} b_j<\infty$. On the constructed event the finitely many possible crossings all have strictly cheaper routes through $z$ using finitely many original edges. Every large enough interval contains those routes. This rules out strict crossings in the auxiliary graph of that interval, since all replacements are admissible, even if some of the unit steps elsewhere are auxiliary steps. It proves the claimed property. By stationarity and ergodicity the successful points have positive asymptotic density on each side.

## 2. Effect of an edge far from the endpoints

Fix one original edge $e$ and resample it independently. The only possible change to auxiliary unit steps is at the same left vertex or the preceding one, by the test construction. For this section put
$$
                  \partial_e D(I)=D^{\mathrm{new}}(I)-D(I).
$$
Almost surely this quantity is eventually the same for all intervals with both endpoints sufficiently far out on opposite sides of the fixed edge.

Here is why one can use common cut points in the old and new configurations. The indicator of success at $z$ in §1 is a translate of a measurable function of the independent edge array. Its change probability under resampling $e$ tends to zero as $|z|\to\infty$, by approximation in probability by functions of finitely many coordinates. The fraction of mismatches thus tends to zero in probability on long intervals out of the origin on either side. Since successes have positive density almost surely, common successes exist arbitrarily far out on each side almost surely. For example, the probability of none after any given distance is bounded by the probability of none up to a further endpoint, which tends to zero by the density and mismatch bounds.

Choose common points $z_-<z_+$ strictly enclosing the edge and any affected unit step. Once both cuts apply, the optimum splits at these two vertices into the sum of the three interval optima. Indeed no strict crossing can be used at either point and a simple optimal path cannot visit the same point twice. All charged steps wholly inside each piece are the same in its own interval problem. The outer two costs are unchanged by resampling. Thus the difference is exactly $\partial_e D([z_-,z_+])$ for all sufficiently large intervals.

We record the uniform integrability needed below. For a fixed length $j$, the change is bounded in absolute value, uniformly in the interval, by a variable with finite moments of every order. A unit-step detour using a family unaffected by the edge suffices for replacing any traversed edge of length $j\ge2$. Use the other family for replacing a changed auxiliary step. In the case without auxiliary steps use actual unit paths, including the two versions of an original unit edge when $j=1$. If there are auxiliary steps, they can replace any original unit edge and are unaffected by its resampling. These bounds apply in both directions. By translation invariance and dominated convergence,
$$
  E|\partial_e D(I)-\partial_e D(I')|^2\to0                         \tag{G13}
$$
uniformly as both intervals contain the fixed edge ever more deeply. The uniformity follows also by taking the supremum over the countable collection of such intervals before applying dominated convergence.

## 3. Independent blocks

Fix $l\ge2$. Take the complete disjoint blocks of $l$ vertices
$$
        I_k=[kl,kl+l-1]\subset[0,n],\quad k\ge0,\qquad
        U_{n,l}=\sum_k D(I_k).
$$
For fixed $l$ these are independent identically distributed costs of finite variance, since the sets of possible left vertices are disjoint. We claim
$$
      \lim_{l\to\infty}\ \limsup_{n\to\infty}
           n^{-1}\operatorname{Var}\big(D([0,n])-U_{n,l}\big)=0 .   \tag{G14}
$$

Apply Efron–Stein to the difference. Only coordinates whose left vertex belongs to $[0,n]$ can contribute. Each affects at most one block. The mean squared change due to a fixed such coordinate of length $j$ is bounded, in the full interval and the block, by
$$
    C\left(\mathbf{1}_{\{j=1\}}+j^{1-\beta}b_j+e^{-c\sqrt j}\right).
$$
This is the single-coordinate calculation in (G7). The exponential term comes from reaching the corresponding auxiliary test and applies even to tests extending outside the block. The bound is summable in $j$. For any fixed $j$, use (G13) when both the edge and its possible affected unit step are deep inside a complete block. At a fixed depth requirement $k$, the remaining left vertices number at most $C(n/l+1)(k+j+2)+l$. Their contribution divided by $n$ vanishes as $n$ then $l$ tend to infinity. Sending $k$ to infinity proves the claim for this length. Summability gives (G14).

Let $\sigma_l^2=l^{-1}\operatorname{Var}D([0,l-1])$. By the centered $L^2$ triangle inequality, (G14) implies that $\sigma_l$ is Cauchy, with limit $\sigma$, and $\operatorname{Var}D([0,n])/n\to\sigma^2$. For fixed $l$ the centered block sum divided by $\sqrt n$ converges to $N(0,\sigma_l^2)$ by the ordinary central limit theorem. Testing bounded Lipschitz functions and then sending $l$ to infinity proves the corresponding limit with $\sigma$ for the centered full interval cost. Since $J_n=o(n)$ by summability of $j^{1-\beta}b_j$, (G8) transfers both conclusions to $T_n$. The mean error is bounded by (G9).

## 4. Positive variance

We finish by giving a uniform contribution from each interior original unit edge $(i,i+1)$. Choose two disjoint small bounded intervals of its cost, both with positive probability, separated by a positive gap. There are such intervals arbitrarily close to zero by regular variation. Make their upper endpoints smaller than the deterministic lower bound on auxiliary charges if those are present.

With probability bounded below over the other edges, every large enough interval with this edge deep inside must cross that bond directly, for every value in either of the chosen cost intervals. To check this repeat §1 on $(-\infty,i]$ and $[i+1,\infty)$. Require all other crossing edges to cost more than the two cheaper side routes plus the **upper bound** on the given unit price. In this construction choose the side allowance $C$ and the finite length threshold first, using $(C+1)j$ on long crossings. Then choose the two unit price intervals sufficiently low for the finitely many short crossing tests, and impose the small side-unit prices as before. The event has positive probability independently of the varied price. Only finitely many candidate crossing edges need be excluded in finite intervals, uniformly over both price ranges. Indeed the unit-path bounds used for summability continue to hold when that one unit price is replaced by its upper bound. An auxiliary step across this bond, if present, costs strictly more than its original edge. This proves the assertion. Consequently the forcing event holds with probability at least a fixed $p>0$ whenever the distance of the bond from both endpoints exceeds a sufficiently large fixed number.

The conditional mean of $D([0,n])$ given this original unit cost is nondecreasing in the cost. No auxiliary test reads original unit edges. Between any two prices in the two ordered intervals the increase in that conditional mean is at least $p$ times their gap, since on the forcing event the change equals the price difference. The variance of this conditional mean is therefore bounded below by a strictly positive constant independent of the interior bond. The centered conditional means for distinct unit bonds are orthogonal projections onto mutually orthogonal single-coordinate subspaces. Their variances sum to a lower bound for the full variance. This proves $\sigma>0$ and completes (G2).
