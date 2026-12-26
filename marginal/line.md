# Passage at the marginal exponent on the line

## 1. Statement

Take independent copies of $\omega$ on the unordered pairs of distinct integers, where
$$
     \Pr(0<\omega\le\infty)=1,\qquad
     F(u)=\Pr(\omega\le u)\sim u^s\quad(u\downarrow0),\qquad s>0.
$$
Write $L$ for a positive measurable slowly varying function at infinity. The time of an edge $e$ of length $j$ has the form
$$
     \tau_e=j^{1+2/s}L(j)^{-1/s}\omega_e.
$$
Let $T$ denote passage by arbitrary finite paths on the line, using the infimum over these paths. There is no upper-tail assumption. For the exponential rates $L(j)/j^3$ of [PC-12910](../README.md), take $s=1$ and standard exponential noise.

Set
$$
 H_n=1+\sum_{j=1}^n L(j)/j,\qquad h_n=H_n^{-1/s},\qquad q_n=L(n)/H_n .
$$
There are nonincreasing positive deterministic numbers $\mu_n$ defined below such that
$$
   \frac{T(0,n)}{n\mu_n}\longrightarrow1\quad\text{in every finite }L^p,\qquad
   \mu_n\asymp h_n.                                                  \tag{L1}
$$
In the case $H_\infty=\infty$ we have
$$
                 \mu_n\sim \left(\frac{s+1}{s H_n}\right)^{1/s}.   \tag{L2}
$$
In the case $H_\infty<\infty$ the positive limit $\mu$ of $\mu_n$ is the usual time constant and
$$
          \mu_n-\mu\sim \frac{\mu^{s+1}}{s+1}
                             \sum_{j>n}\frac{L(j)}j .                \tag{L3}
$$
[The fluctuations](stable.md) have a one-stable law in both cases.

We use the uniform convergence theorem and Potter bounds for slowly varying functions, as in Bingham, Goldie and Teugels, *Regular Variation*, Theorems 1.2.1 and 1.5.6. In particular $q_n\to0$, since for every fixed $A>1$ the part of $H_n$ from $n/A$ to $n$ is asymptotic to $L(n)\log A$. Hence $H,h,q$ are slowly varying. For any positive slowly varying $b$, dyadic summation using the Potter bound with an exponent less than one gives
$$
          \sum_{j\le n} b_j=O(n b_n),\qquad
          \sum_{j>n} b_j/j^2=O(b_n/n).
$$
All finite initial terms can be covered by enlarging constants. Write $F_j(u)=\Pr(\tau_e\le u)$ at length $j$. For all $u\ge0$,
$$
                     F_j(u)\le C\,L(j)u^s/j^{s+2}.                 \tag{L4}
$$
The ratio to $L(j)u^s/j^{s+2}$ tends to one uniformly for $0<u\le C'j$ as $j\to\infty$, for each fixed $C'$.

## 2. Interval distances and upper moments

For noise with all positive moments, use the actual edges alone in the interval distances below. In general we add auxiliary unit steps. We give their precise definition because they let us use finite intervals even if some edges have infinite cost.

Reserve the lengths $r^2,r^2-1$ for integers $r\ge2$. For the unit step from $i$ to $i+1$ test the two edges from these vertices to $i+r^2$. A success means both noises are at most one. For each of the two parities of $r$ use the first success. Charge the sum of the **deterministic** time factors $j^{1+2/s} L(j)^{-1/s}$ for its two lengths. Include both options, usable in either direction. Within each family the success index has an exponential tail, as distinct tests use distinct edges. Its charge has all moments by slow variation, and the step can be realized on the full line at no greater cost. Each original edge is tested for at most one unit step. The lengths outside the reserve remain independent of all auxiliary steps. When there are no auxiliary steps we take the reserve to be empty.

For an integer interval $[x,y]$, $x\le y$, let $D_m(x,y)$ be the minimum cost from $x$ to $y$ with vertices in the interval and original edges of length at most $m$, allowing the above unit steps. These count as single steps in the interval even if their realization leaves it. We write $D_m$ also with endpoints in reverse order. Define
$$
          \mu_m=\lim_{N\to\infty} N^{-1} E D_m(0,N)
               =\inf_{N\ge1} N^{-1} E D_m(0,N).
$$
Concatenation and stationarity give subadditivity, and the unit steps give integrability. This sequence is nonincreasing.

For every fixed $P\ge1$ we claim
$$
         \|D_m(0,l)\|_P\le C_P\,l h_l,\qquad l\ge1,\quad m\ge l/2 . \tag{L5}
$$
The bound also applies when one of the two auxiliary families is omitted. In each case start with a path of unit steps of bounded $L^P$ cost per site. Use only these steps and nonreserved original edges of length at least two for the following construction.

Choose a large fixed integer $D$ and let $R_i=D^i$. At stage $i$, starting at a sufficiently large $i_0$, use as new edges lengths in $[R_i,2R_i)$ outside the reserve. Suppose the preceding stage has an interval walk of cost norm at most $a l+b$ for every length $l$, with $a$ uniformly bounded from above. Start with $a$ a fixed bound on the unit cost norm and $b=0$. Put
$$
       R=R_i,\qquad u=\min(1,a^s L(R)),\qquad H=\lceil 16 R/u\rceil.
$$
In each full block of length $H$, seek an edge in the new band inside the block of cost at most $a R/4$. There are at least $cHR$ choices, since the reserve contains $O(\sqrt R)$ lengths in the band. Each qualifies with probability at least $c\,a^s L(R)/R^2$ by the lower-tail assumption. Independence gives a success probability at least $\rho>0$ uniform in the stages. Take the first qualifying edge in a fixed order on success and traverse it forward. Fill the remaining one or two gaps by the preceding construction. It is independent of the current band for deterministic gap endpoints.

Writing $I$ for success, the conditional cost norm is at most $a(H-3RI/4)+2b$. Since $(1-x)^P\le1-x$ on $[0,1]$, the norm of $H-3RI/4$ is at most $H-\gamma R$ for $\gamma=\rho/(2P)$. Maintain $b\le2aR/D$, with $D>16/\gamma$. Thus the full block costs at most $a(H-\gamma R/2)$ in norm. Use the preceding stage on any remainder. The triangle inequality gives the next coefficients
$$
          a'=a(1-\gamma R/(2H)),\qquad b'=2a'R,
$$
since the rounding loss from the block count plus $b$ is at most $a\gamma R/2+b\le b'$. The argument needs no independence between the old walks.

Each update increases $A=a^{-s}$ by an amount comparable to $\min(A,L(R_i))$. Eventually $L(R_i)/A$ is small before each update. Indeed its successive ratio is bounded by $L(R_{i+1})/L(R_i)\to1$, and is bounded strictly below one at all sufficiently late stages where the quantity is above any fixed positive threshold. It must drop below this threshold and subsequently stays below twice the threshold. Thus $A$ after stage $i$ is comparable to $1+\sum_{k=i_0}^i L(R_k)$, by the update. Stop at the last $R_i\le l/4$. The sum is comparable to $H_l$ by uniform convergence on fixed multiplicative intervals. The norm bound $a(l+2R_i)$ proves (L5), with the initial unit paths for bounded $l$.

In particular $\mu_m\le C h_m$. For the lower bound assign to each elementary cut $(i,i+1)$ the minimum of one and all ratios $\tau_e/j$ for original edges of length $j\le m$ spanning it. In the case with auxiliary steps include their charges for this cut as well. Those charges are bounded below by a positive constant, since the deterministic factors diverge. Every admissible walk pays at least the sum of these cut values over the interval. At any one cut, with $c>0$ sufficiently small, the chance of a value below $c h_m$ is bounded by
$$
        \sum_{j\le m}j F_j(c j h_m)\le C c^s h_m^s H_m\le1/2.
$$
This proves $\mu_m\asymp h_m$.

## 3. Crossing costs and fluctuations of interval distances

For $e=(x,y)$ of length $j=y-x\ge2$ write $R_e=D_{j-1}(x,y)$. Call $e$ eligible if $\tau_e\le R_e$. An optimal interval walk can use an original edge of length at least two only if it is eligible, since a cheaper interval replacement would be available. In taking moment bounds involving the edge time, write $R_e^*$ for the same distance with the auxiliary family that tests length $j$ removed, if there is such a family. All starred distances for this $e$ with length cutoff below $j$ are independent of $\tau_e$, and dominate the unstarred distances.

For a cut point $z\in\mathbb Z$ define the cost
$$
 B_m(z)=\sum_{x<z<y,\ j=y-x\le m}
         \mathbf{1}_{\{\tau_e\le R_e\}}\,[D_{j-1}(x,z)+D_{j-1}(z,y)] .
$$
By (L4), (L5) and Hölder's inequality,
$$
  \Pr(\tau_e\le R_e)\le C q_j/j^2,\qquad
  \delta_m:= E B_m(z)\le C\sum_{j\le m}h_j q_j
                            \le C m h_m q_m.                       \tag{L6}
$$
Indeed, dominate the event by $\{\tau_e\le R_e^*\}$ and both costs by their starred versions. Each cost has norm of any fixed order at most $C j h_j$ by (L5) and the Potter bound for smaller distances, and the conditional probability is at most $C L(j)(R_e^*)^s/j^{s+2}$. There are at most $j$ candidate edges per length at $z$.

For $x<z<y$,
$$
     0\le D_m(x,z)+D_m(z,y)-D_m(x,y)\le B_m(z).
$$
Cut an optimal simple path on its first reach of $[z,\infty)$ and its last departure from $(-\infty,z]$. Keep the parts on the respective sides, replacing any strict crossing by the appropriate segment to or from $z$ charged in $B_m(z)$. A visit to $z$ itself costs no extra connection. Even if the same edge crosses in both operations, each side of its charge is used only once. The retained pieces lie in the two required intervals. Splitting a long interval into equal ones and taking expectations therefore gives
$$
              0\le E D_m(0,l)-l\mu_m\le\delta_m                    \tag{L7}
$$
for every $l\ge1$.

We also have
$$
            \operatorname{Var} D_m(0,l)
             \le C l\,m h_m^2 q_m .                               \tag{L8}
$$
Use the Efron–Stein inequality on the independent edge variables, bounding the squared positive change upon resampling. For countably many variables, apply the finite inequality to conditional expectations given the first $N$ coordinates and use Jensen's inequality for the differences and $L^2$ convergence. The variable is square integrable by the unit-step bound.

To detail the change, retain an old optimal simple path. Each traversed auxiliary step whose price may change is replaced by the option of the other family. A tested edge with index $r$ can affect that price only if the earlier tests in its parity all failed. The expected squared cost of this replacement is $O(\exp(-c r))$, using the moments of the other family and the exponential tail. There are at most $2l$ tested edges per $r$ for the interval. This accounts also for tests with a far endpoint outside the interval. The total bound from this source is $O(l)$.

If the resampled original edge $e$ was traversed, for $2\le j\le m$ we can replace it by the starred detour $R_e^*$ unchanged by the resampling. Its expected squared charge, including eligibility, is bounded by
$$
       E[(R_e^*)^2 F_j(R_e^*)]\le C h_j^2 q_j
$$
by (L4)–(L5). A resampled original unit edge costs a bounded second moment to bypass by the auxiliary steps, or to traverse again in the all-moments case. At most one tested auxiliary charge and one traversed original edge are affected by any single coordinate. Squaring their sum thus costs a constant factor. There are at most $l$ original edges per length. Summation gives (L8), absorbing $O(l)$ since $m h_m^2 q_m$ tends to infinity.

Consequently as $m,l$ tend to infinity with $m/l$ bounded above and bounded away from zero,
$$
               \frac{D_m(0,l)}{l\mu_m}\longrightarrow1
                            \quad\text{in every finite }L^p.       \tag{L9}
$$
Use (L6)–(L8) first for $L^2$. Higher moment bounds follow from (L5), dividing the interval into a bounded number of comparable pieces when needed.

## 4. Inserting a new length

For $j\ge2$ let $\Delta_j=\mu_{j-1}-\mu_j$. An optimal walk with cutoff $j$ can be converted to one with cutoff $j-1$ by replacing every edge of length $j$ with its old interval route. Sum the positive losses over all possible length-$j$ edges in $[0,N]$, take expectations, divide by $N$ and send $N$ to infinity. Thus
$$
  0\le\Delta_j\le E[(R_e-\tau_e)_+]\le C h_j q_j/j                    \tag{L10}
$$
by domination with the starred route. In particular $\mu_j/\mu_{j-1}\to1$. For a nonreserved length $j$, the old distances are independent of all new edges. Put $v=\mu_{j-1}$. Then (L9) gives
$$
 E[(R_e-\tau_e)_+]
       = E\int_0^{R_e} F_j(u)\,du
       \sim \frac{v^{s+1}L(j)}{(s+1)j}
       \sim E[(jv-\tau_e)_+].                                      \tag{L11}
$$
Indeed use the uniform asymptotic after (L4) at bounded multiples of $jv$ and uniform integrability of $(R_e/(jv))^{s+1}$ for the remainder.

For the other direction select length-$j$ edges in $[0,N]$ whose cost is less than $jv$. Retain each selected edge having no other selected edge overlapping its interior. Given its own time and selection, the chance of discarding it is at most $2j F_j(jv)=O(q_j/j)$. Join the retained edges from left to right with old interval paths. Their gap endpoints are determined by the new edges, so by (L7) the conditional expected charge on each gap is at most its length times $v$, plus $\delta_{j-1}$. This includes the two end gaps and the case with no retained edge. Comparing to $Nv$ and passing to the limit gives
$$
 \Delta_j\ge (1-O(q_j/j)) E[(jv-\tau_e)_+]
                 -\delta_{j-1}F_j(jv).
$$
The last term is $O(h_j q_j^2/j)$ by (L6). This proves
$$
     \Delta_j\sim\frac{\mu_{j-1}^{s+1}L(j)}{(s+1)j}
                       \quad(j\to\infty\text{ outside the reserve}).\tag{L12}
$$

The reserve has $\sum_{j\ \mathrm{reserved}}L(j)/j<\infty$, and its contribution above $n$ is $O(L(n)/\sqrt n)$ by dyadic summation. Thus (L10)–(L12) applied to $\mu_j^{-s}-\mu_{j-1}^{-s}$ give (L2) when $H_\infty=\infty$. When $H_\infty<\infty$, the tail sum of (L12) gives (L3), since the full tail of $L(j)/j$ dominates a fixed positive multiple of $L(n)$. In both cases $\mu_n$ is slowly varying.

## 5. Removing interval constraints

A finite path in the original metric may first be modified, without increasing its cost, so that each original edge of length at least two is eligible. Replace ineligible edges by the old routes defining $R_e$, iterating in strictly decreasing length. Keep auxiliary steps as single steps throughout. Conversely any path with the auxiliary steps can be realized on the full line at no greater cost.

For $m\le n$, consider any such modified path from 0 to $n$ whose original edges of length exceeding $m$ have intervals disjoint from $[0,n]$. It costs at least
$$
                  D_m(0,n)-B_m(0)-B_m(n).                        \tag{L13}
$$
Indeed take the first reach of $[n,\infty)$ and the last visit to $(-\infty,0]$ before this reach. The middle vertices lie in $(0,n)$. Replace a strict crossing into that interval at the left by the charge from 0 to its inside endpoint, and likewise at the right. If one edge crosses the entire interval, $m\le n$ makes it $(0,n)$ and it is already allowed.

For $m=n$ exclude edges with intervals meeting $[0,n]$ and length $j>n$ with time at most $C n h_n$. Their total probability is at most
$$
       \sum_{j>n}(n+j+1)F_j(C n h_n)=O_C(q_n)\to0                 \tag{L14}
$$
by (L4) and Potter bounds with exponent less than $s$. By (L9), $D_n(0,n)\le C n h_n$ with high probability for a sufficiently large fixed $C$. On these events every original path of cost below $D_n(0,n)$ obeys (L13) after modification. Also $T(0,n)\le D_n(0,n)$. By (L6) the boundary losses are negligible on scale $n h_n$. This proves (L1) first in probability and then in all finite moments by (L5). Kingman's theorem identifies the ordinary time constant since the original distances are stationary and subadditive under ergodic shifts and have finite mean by the unit-step construction.
