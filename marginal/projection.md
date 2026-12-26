# Replacing edge effects by independent savings

Use [the notation and bounds (G4)–(G9)](linear.md) with $H_\infty=\infty$. Write
$$
      P_e=(\mu j-\tau_e)_+,\qquad
      Q_{m,n}=\sum_{e\subset[0,n],\,j\le m} P_e
$$
where $j$ denotes length. The sum uses all original edges, including any reserved lengths. Its terms are independent. We prove that
$$
        \operatorname{Var}\big(D_m(0,n)+Q_{m,n}\big)
                   =o(n H_m),\qquad n\ge m\to\infty .             \tag{G10}
$$
This compares fluctuations after centering. The uncentered sum counts many overlapping opportunities.

## 1. Response of one edge

Take a nonreserved edge $e=(x,y)$ of length $2\le j\le m$ in the interval. Within $[0,n]$ and cutoff $m$ delete $e$ and denote resulting distances by $d^-$, with arbitrary endpoints in the interval. These are independent of $\tau_e$. By minimizing over the two orientations and the option to omit the edge,
$$
  D_m(0,n)=d^-(0,n)-(C_e-\tau_e)_+,
$$
where
$$
 C_e=d^-(0,n)-
        \min\{d^-(0,x)+d^-(y,n),\ d^-(0,y)+d^-(x,n)\}.
$$
Each candidate is a walk and a shortest simple path uses an edge at most once. The triangle inequality gives $C_e\le d^-(x,y)\le R_e$.

In fact $C_e/j\to\mu$ in probability as $j\to\infty$, with error probabilities uniform in $n\ge m\ge j$ and the deterministic position of the edge. To see this, split the deleted interval problem at $x,y$. The middle piece has interval cost $R_e$, since its only possible edge of length $j$ is deleted. The outside pieces restricted to their respective intervals cost at least $d^-(0,x)$ and $d^-(y,n)$. The two splitting charges are uniformly tight. Indeed every strict crossing in a deleted optimum has cost at most the cost of the unit-step path between its ends. The unit path avoids the deleted edge. For a crossing of length $k$, use a starred unit path if needed for independence of its own edge time. Then by (G4) the probability this crossing is competitive is at most $C b_k k^{-\beta-1}$. The probability at a given cut of even one such crossing of length at least $l$ is bounded by
$$
                          C\sum_{k\ge l} b_k k^{-\beta}\to0 .
$$
For the finitely many shorter crossings the unit paths supply tight charges. This proof works in each successive split and uniformly for cuts at the endpoints. Hence $C_e\ge R_e-O_P(1)$ as asserted, using the convergence of $R_e/j$ from (G7).

Set $W_e=(C_e-\tau_e)_+-(\mu j-\tau_e)_+$. Conditional on the other variables,
$$
   E[W_e^2\mid\text{other edges}]
       \le |(C_e)_+-\mu j|^2 F_j(R_e\vee \mu j).
$$
By (G4) and the uniform moments of $R_e/j$, the right side divided by $j^{1-\beta} b_j$ is uniformly integrable and tends to zero in probability. Therefore
$$
                  E W_e^2=o(j^{1-\beta} b_j)                      \tag{G11}
$$
uniformly in the allowed parameters.

Resampling this edge in $D_m+Q_{m,n}$ changes only the signed error $-W_e$ in the conditional decomposition. Its mean square change is at most $4 E W_e^2$. For reserved lengths use the squared change bounds of (G7) and the direct bound $E P_e^2\le C j^{1-\beta}b_j$ from (G4). Include the $O(n)$ cost from all auxiliary tests, even those involving edges outside the interval. The length-one terms also sum to $O(n)$. The reserve satisfies
$$
             \sum_{j\le m,\ \mathrm{reserved}} j^{1-\beta}b_j
                              =o(H_m)
$$
by comparing counts on each dyadic band with those on the full band and using divergence. Thus Efron–Stein and (G11) give (G10).

## 2. At the Gaussian boundary

Let $\beta=2$. Then $H_m$ is slowly varying with $b_m=o(H_m)$ as in [§1 for the marginal law](line.md). Direct integration gives
$$
 E P_e^2=2\int_0^{\mu j}(\mu j-u)F_j(u)\,du
                 \sim K b_j/j,\qquad
 E P_e=O(b_j/j^2).                                               \tag{G12}
$$
The limit follows from (G4) with $u=jt$ and dominated convergence. The factor $K$ comes from $2\int_0^\mu(\mu-t)t^s dt$. The number of edges of length $j$ is $n+1-j$. Replacing this by $n$ in the variance sum costs $O(m b_m+1)$ for $m\le n$, negligible compared to $n H_m$. Consequently
$$
              \operatorname{Var}Q_{m,n}\sim K n H_m
                     \quad(n\ge m\to\infty).
$$
Take $m=n$ first. By (G10) and the triangle inequality in centered $L^2$ this gives the same asymptotic for $D_n(0,n)$. Since $J_n=O(n b_n)=o(n H_n)$, (G8) transfers it to $T_n$.

For the Gaussian limit, instead take $m$ as in (G1). We have $m\to\infty$, $m^2\sim n H_m$ by comparison with the preceding integer, and $m=n^{1/2+o(1)}$. The centered independent summands of $Q_{m,n}$ satisfy Lindeberg's condition on scale $m$. Indeed summands with centered absolute value above $\eta m$, for fixed $\eta>0$, require $j\ge \eta m/\mu$. Their total variance is at most $C_\eta n b_m=o(m^2)$ by (G12) and slow variation. Hence the centered $Q_{m,n}/m$ converges to $N(0,K)$. By (G10) the centered $D_m(0,n)/m$ has the same limit. Now $H_n=o(m)$ and $n b_m/m=o(m)$. The $L^1$ estimate (G9) transfers convergence to $(T_n-n\mu)/m$, proving (G1). For $L=1$ and exponential noise, $H_m\sim\log m\sim(\log n)/2$.

## 3. Below the Gaussian boundary

Let $1<\beta<2$. Put $m=m(n)$ as in (G3), so $m^\beta\sim n b_m$ and $m=n^{1/\beta+o(1)}$. For fixed $A>1$ take $M=\lfloor A m\rfloor$. Here $H_M=O(M^{2-\beta}b_M)$ by Potter bounds. Thus (G10) with $M$ in place of its cutoff gives
$$
      \frac{D_M(0,n)-E D_M(0,n)}{m}
       =-\frac{Q_{M,n}-E Q_{M,n}}m+o_P(1).
$$
The left side differs from $(T_n-E T_n)/m$ by a variable with upper limiting $L^1$ norm at most $C A^{1-\beta}$, by (G9). Indeed $H_n=n^{2-\beta+o(1)}=o(m)$ since $2-\beta<1/\beta$. This also permits replacing $E T_n$ by $n\mu$.

To compute the limit, first keep only lengths $\epsilon m<j\le A m$. For $y=j/m$ in this band, (G4) gives
$$
                    nm F_j(m z)\sim y^{-s-\beta-1} z^s
$$
uniformly at $z$ in a compact subset of $(0,\infty)$. Monotonicity and continuity of the limiting power give uniform absolute convergence down to zero. As in [the Poisson limit for index one](stable.md#3-limit-of-the-jump-process), the profitable edges with coordinates $(y,z)=(j/m,\tau_e/m)$ converge to a Poisson process with intensity
$$
         s y^{-s-\beta-1} z^{s-1}dy\,dz,\qquad
         \epsilon<y\le A,\quad 0<z<\mu y .
$$
The factor $n+1-j$ is uniformly asymptotic to $n$. The finite-band sums of $(\mu y-z)$ converge together with their means by bounded marks and convergence of the intensity measures. Terms at $j\le\epsilon m$ have total variance after normalization bounded in upper limit by $C\epsilon^{2-\beta}$, using $E P_e^2\le C j^{1-\beta}b_j$ and dyadic summation.

Let $\epsilon\downarrow0$ and $A\uparrow\infty$. The limit is the fully compensated integral of $-(\mu y-z)$ against the displayed process on the entire wedge. Its small-$y$ part converges in $L^2$, its large-$y$ part in $L^1$, by the integrals of $y^2$ and $y$ on the respective ranges. The Lévy mass of jumps below $-x$ is
$$
      \int_{x/\mu}^\infty y^{-s-\beta-1}(\mu y-x)^s\,dy
               =\mu^{s+\beta}\mathrm B(s+1,\beta)x^{-\beta}.
$$
This proves (G3).
