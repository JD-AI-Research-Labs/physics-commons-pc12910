# Single-jump deviations and the actual variance

This addition to [the one-dimensional laws](README.md) computes the variance below the Gaussian boundary, including the marginal speed regime. On a fixed fraction of the full distance, a saving can come from an edge whose one or both endpoints lie **outside** the interval. This changes the leading constant. For the pure cubic exponential rate we get
$$
       \operatorname{Var} T(0,n)\sim
                     8(3-4\log 2)\frac{n^2}{(\log n)^3}.           \tag{D1}
$$

## 1. Statement

Here $1\le\beta<2$. Use one of the following settings and write $T_n=T(0,n)$.

* For $\beta=1$ use [the marginal model](line.md) with $F(t)\sim t^s$ as $t\downarrow0$. Take $m=m(n)$ from [the one-stable law](stable.md), and put $d_j=\mu_j$ and $p_j=d_j^s L(j)$.
* For $1<\beta<2$ use [the adjacent linear model](linear.md), including its regularly varying lower tail. Take $m=m(n)$ from (G3) and put $d_j=\mu$ and $p_j=\mu^s j^{1-\beta} b_j$.

In both cases $p_j$ is regularly varying with index $1-\beta$, tends to zero, and $n p_m/m$ tends to a strictly positive finite constant. Let $d=d_m$, so $nd$ is the center at the typical fluctuation scale. For $\beta=1$ we have $d_j/d\to1$ uniformly on $m\le j\le n$, by the estimate of $H_n/H_m$ in [the truncation argument](stable.md#1-truncation-errors).

For $0<y<2$ set $a(y)=1-|1-y|$. For each $u>0$ define
$$
  I(u)=\int_0^2 y^{-s-\beta-1}
       \left[ |1-y|(a(y)-u)_+^s+
                         \frac{(a(y)-u)_+^{s+1}}{s+1}\right]dy .
$$
Then
$$
        \frac{\Pr(nd-T_n>u n d)}{p_n}\longrightarrow I(u).
                                                                    \tag{D2}
$$
At every intermediate scale $m\ll k\ll n$, meaning $k/m\to\infty$ and $k/n\to0$, we have
$$
    \frac{\Pr(nd-T_n>u k d)}{n p_k/k}
                        \longrightarrow u^{-\beta}\mathrm B(s+1,\beta).
                                                                    \tag{D3}
$$
In both statements, replacing $nd-T_n$ by $T_n-nd$ gives limit zero. For example, at exponential rates $j^{-3}$, $d=\mu_m$ and the equivalent for $\Pr(n d-T_n>t)$ is $2n/(t\log^2 n)$ whenever $n/\log^2 n\ll t\ll n/\log n$. The deterministic center matters because of the mean shift in (S9).

The variance is
$$
 \begin{aligned}
     \operatorname{Var} T_n &\sim V_{\beta,s}\,p_n (nd)^2,\\
     V_{\beta,s}
      &=\frac{2}{(s+1)(s+2)}\int_0^2 y^{-s-\beta-1}
       \left[ |1-y| a(y)^{s+2}+\frac{a(y)^{s+3}}{s+3}\right]dy .
 \end{aligned}                                                    \tag{D4}
$$
In particular this variance is finite for each $n$ even with positive mass on infinite edge costs, by the auxiliary unit routes.

## 2. Short edges

Allow $k=n$ as well as the intermediate scales, taking integer $k$ throughout. Rounding real $k$ in (D3) gives the same result by monotonicity in the deviation threshold and continuity of the limit in $u$. Put $r=n p_k/k\to0$, take $0<\epsilon<1$ fixed and put $b=\lfloor\epsilon k\rfloor$. Use $D_b$ as in the interval estimates. As in (G6), in **both** settings denote by $B_b(z)$ twice the maximum of the terms charging eligible strict crossings of $z$ in the cut bound (L6), or zero for an empty maximum. All deterministic uses of the bound still hold since at most two strict crossings contribute.

For each fixed $C_0$ and all $1\le l\le C_0 n$ we have
$$
 \limsup_n \sup_l
 \frac{E[(D_b(0,l)-l d)^2]+E B_b(0)^2}{(kd)^2 r}
                   \le C\epsilon^{2-\beta},                      \tag{D5}
$$
where $C$ may depend on $C_0$ and is independent of fixed $\epsilon$.

Here are details. In either model a length-$j$ crossing has probability at most $C p_j/j^2$ of eligibility and expected squared detour charge including eligibility at most $C d_j^2 p_j$. This follows by the starred calculation in (L6)–(L8) or (G5). Sum over at most $j$ crossings per length, bounding the maximum squared by a sum of squares. Hence
$$
    E B_b(0)^2\le C b^2 d_b^2 p_b,\qquad
    \operatorname{Var} D_b(0,l)\le C l b d_b^2 p_b ,
$$
using (L8) or (G7) and summing powers by Potter bounds. Since $d_b/d\to1$ and $p_b/p_k\to\epsilon^{1-\beta}$, these give the right power in (D5). The mean error relative to $l\mu_b$ is bounded by $E B_b(0)$ by splitting intervals.

For $1<\beta<2$, $n|\mu_b-d|/(kd)=O_\epsilon(r)$ by (G7). For $\beta=1$, use (L10) and $b\ge m$ eventually. With $0<\eta<1/3$ the Potter bound gives
$$
 \frac{n|\mu_b-d|}{kd}
     \le \frac{C n}{k}\sum_{m<j\le b}\frac{p_j}j
     \le C(m/k)^{1-\eta},\qquad
 r\ge c(m/k)^{1+\eta}.
$$
The squared mean discrepancy due to the choice of speed is therefore $o(r)$ on dividing by $(kd)^2$. This proves (D5). In particular $T_n\le D_b(0,n)$ already yields the upper deviation statement on sending $\epsilon$ down to zero.

For any fixed $0<\delta<C_0$, uniformly in deterministic $l\in[\delta n,C_0 n]$,
$$
                        T(0,l)=l d+o_P(kd).                       \tag{D6}
$$
To prove it take the short cutoff $\lfloor\epsilon' k\rfloor$ with $0<\epsilon'<\delta$. Use (D5) and the deterministic bound (L13) for paths modified to use only eligible original edges of length at least two. The probability of any eligible edge of length between the cutoff and $l$ meeting $[0,l]$ is bounded by
$$
            C l\sum_{j\ge\lfloor\epsilon' k\rfloor} p_j/j^2
                         =O_{\epsilon',C_0}(r).
$$
For lengths $j>l$ it suffices to exclude those of cost at most $C n d$, as the short interval cost is below this bound with high probability. The resulting union bound is $O_{\delta,C_0}(p_n)$ by (L14) or (G4). All these probabilities vanish. Translation and reflection give (D6) for the corresponding unrestricted distances at any positions.

## 3. Reduction to candidate edges

Write $e=(i,i+j)$ and consider only edges with $-j\le i\le n$, whose intervals meet $[0,n]$. Fix $A>2$. A candidate is such an edge with $b<j\le A k$ and $\tau_e\le 2 A k d$. The expected number is $O_{\epsilon,A}(r)$ by (L4) or (G4), and the probability of at least two is $O_{\epsilon,A}(r^2)$ by independence.

For the intermediate scale $k\ll n$, the probability of a lower deviation in (D3) **without** a candidate is bounded in upper limit after division by $r$ by
$$
                         C_u\epsilon^{2-\beta}+C A^{-\beta}.      \tag{D7}
$$
Indeed, the short metric and the two cuts cost at most the first term by (D5) and (L13), unless a modified path uses a longer edge meeting the interval. For $A k<j\le n$ sum the eligibility bounds to get at most $C n p_{\lfloor A k\rfloor}/(A k)$, which gives the second term. For $j>n$ and cost at most $nd$ the bound is $O(p_n)=o(r)$ by regular variation. In the band $(b,A k]$, eligible reserved edges have probability $o(r)$ in total, since there are $O_A(\sqrt k)$ reserved lengths. For a nonreserved edge, its eligibility threshold $R_e=D_{j-1}(i,i+j)$ is independent of $\tau_e$ and $R_e/(jd)\to1$ in all finite moments with error bounds uniform on that band, by (L9) or (G7) and uniform integrability. Consequently
$$
        E[F_j(R_e)\mathbf{1}_{\{R_e>2 A k d\}}]=o(p_k/k^2)
$$
uniformly by (L4) or (G4). Summation gives the last required $o(r)$.

For $k=n$ we need a squared-error bound. Put $W=(nd-T_n)/(nd)$. Then
$$
   \limsup_n \frac{E[W^2\mathbf{1}_{\{\mathrm{no\ candidate}\}}]}{p_n}
                     \le C\epsilon^{2-\beta}+C A^{-s/2}.          \tag{D8}
$$
Indeed $W_-^2$ is bounded by the squared relative error of the short interval cost. If the short cost exceeds $2nd$, the same bound controls $W_+^2\le1$. Otherwise use (L13) and (D5) unless some edge longer than $A n$ meeting the interval costs at most $2nd$. The probability of that event is bounded by
$$
             \sum_{j>A n}(n+j+1)F_j(2nd).
$$
For $\beta=1$ this is at most $C p_n A^{-s/2}$ by (L4) and Potter bounds with exponent $s/2$. For $1<\beta<2$ use $F_j(2nd)/F_j(j)\le C (n/j)^{s/2}$ for $j>A n$, by the lower-tail Potter bound. Then the sum is at most $C p_n A^{-s/2}$ by summing $b_j j^{-\beta}$ over $j\ge n$ with a Potter exponent smaller than $\beta-1$. This proves (D8), which also controls fixed lower deviations without candidates.

## 4. One conditioned edge

Let $T^{(-e)}$ denote the actual whole-line metric after deleting $e$. It is independent of $\tau_e$. For any deterministic pair of endpoints the chance this metric differs from the original one is at most $C p_j/j^2$ for $j\ge2$. Indeed an edge more expensive than the starred interval detour $R_e^*$ can always be replaced without using it. The starred detour expands to actual walks using only auxiliary tests from the other family when necessary. Use (L6) or (G5) with this independent threshold. Thus (D6) holds also for the deleted metric for candidates in the band, even conditionally on their prices.

The actual passage time is exactly the minimum of the deleted distance and the two costs of using $e$ once, with access to and from its endpoints measured in the deleted metric. This follows by erasing loops and taking infima, and by concatenation in the reverse direction. Put
$$
               x=i/n,\qquad y=j/k,\qquad z=\tau_e/(kd).
$$
For $k=n$, at an edge conditioned to be a candidate, the resulting relative saving $W$ converges in probability, up to a vanishing error, to
$$
              \big(1-|x|-|1-x-y|-z\big)_+ .                       \tag{D9}
$$
The reverse orientation has access length at least $1+y$. For $k\ll n$ and $0<x<1$ away from the endpoints, the saving $(nd-T_n)/(kd)$ similarly equals $(y-z)_++o_P(1)$.

These approximations are uniform away from strips of width $\delta$ in the scaled left coordinate where any of the four access lengths is smaller than $\delta n$. Use (D6) on the complement, conditioning only on the specified edge. For $k\ll n$ also discard starts outside $[0,n]$, which have total candidate probability $o(r)$ since $j=O_A(k)$. The strips have candidate probabilities $O_{\epsilon,A}(\delta r)+o(r)$ by counting possible starts. At $k=n$, the omitted strips and the convergence of squared savings are justified by uniformly bounded conditional fourth moments of $W$. Indeed use $T_n\le T^{(-e)}(0,n)\le D_b^*(0,n)$, with the appropriate starred family removed. The right side is independent of the tested price and has norm $O_\epsilon(nd)$ by (L5) with a bounded subdivision, or by the unit-step bound in the linear case. The same fourth moments and conditional probability $O_{\epsilon,A}(r)$ of another candidate show by Cauchy–Schwarz that counting multiple candidates in the second-moment calculation contributes $o(r)$.

## 5. Integrating the savings

Divide expected candidate counts by $r$. Their intensity in $(x,y,z)$ converges on the fixed band to
$$
                    dx\, y^{-s-\beta-1}dy\, s z^{s-1}dz ,
$$
on the ranges $0<z\le 2 A$, $\epsilon<y\le A$, and $-y\le x\le1$ for $k=n$ or $0\le x\le1$ for $k\ll n$. This follows by lattice summation since $k^2 F_j(kd t)/p_k\to y^{-s-\beta-1} t^s$ uniformly on the band for bounded $t$, using monotonicity down to zero. The test boundaries for strictly positive savings have zero limiting measure. Apply §4, shrink the excluded strips, and send $\epsilon\downarrow0$ and $A\uparrow\infty$ using (D7)–(D8). For intermediate scales one obtains
$$
               \int_u^\infty y^{-s-\beta-1}(y-u)^s\,dy
                          =u^{-\beta}\mathrm B(s+1,\beta).
$$
For $k=n$ and $0<y<2$, the function $1-|x|-|1-x-y|$ is constant with height $a(y)$ on a plateau of width $|1-y|$. It decreases with slope of magnitude two on either side. Its positive part vanishes for $y\ge2$. Integrating the indicator that (D9) exceeds $u$ first over $z$ and then over $x$ gives (D2).

For squared savings, integration in $z$ at positive height $h$ gives $2 h^{s+2}/((s+1)(s+2))$. Integration in $x$ yields the expression for $V_{\beta,s}$, finite since $1-\beta>-1$. This proves $E W^2\sim V_{\beta,s}p_n$. For the variance it suffices to show $(E W)^2=o(p_n)$. By (D8) the no-candidate part divided by $\sqrt{p_n}$ becomes arbitrarily small. For fixed $\epsilon,A$ the candidate part is $O_{\epsilon,A}(p_n)$ by the conditional moment bound. This proves (D4).

For $s=\beta=1$ the integral in (D4) before its prefactor is $5/8$ on $(0,1)$ and $67/8-12\log 2$ on $(1,2)$, the latter by setting $t=2/y-1$. Thus $V_{1,1}=3-4\log2$. At rate $j^{-3}$, $p_n\sim d\sim2/\log n$, giving (D1).

## 6. The moment transition

The same estimates give all positive absolute moments about the typical center. Put
$$
      X_n=\frac{nd-T_n}{md},\qquad
      X=\begin{cases}-Z_1,&\beta=1,\\ -Z_\beta/\mu,&1<\beta<2,\end{cases}
$$
using (S2) at time one or (G3). For $0<q<\beta$,
$$
                        E|X_n|^q\to E|X|^q.                      \tag{D10}
$$
At the transition,
$$
 E|X_n|^\beta\sim
    \beta\,\mathrm B(s+1,\beta)\frac{n}{m^\beta}
                 \sum_{j=m}^n j^{\beta-2}p_j .                    \tag{D11}
$$
For $q>\beta$ we have
$$
 \frac{E|T_n-nd|^q}{(nd)^q p_n}\longrightarrow
     s\,\mathrm B(s,q+1)
     \int_0^2 y^{-s-\beta-1}
         \left[|1-y|a(y)^{s+q}+\frac{a(y)^{s+q+1}}{s+q+1}\right]dy .
                                                                    \tag{D12}
$$
For the cubic rate the first absolute moment of $X_n$ is asymptotic to $\log\log n$. At order two (D12) agrees with (D4).

First, the negative part of $X_n$ has uniformly bounded moments of every fixed order. Here are details to handle large positive cost errors without a moment assumption on the noise. Split $[0,n]$ into $\lceil n/m\rceil$ consecutive intervals of comparable integer lengths $l\in[m/2,m]$, rounding evenly. On each use its interval cost $Y=D_m(0,l)$ translated to the block. The variance and mean bounds of (L6)–(L8) or (G7) imply
$$
       |E Y-l d|\le C m d p_m,\qquad
       \operatorname{Var}Y\le C (md)^2 p_m .
$$
For $\beta>1$ this uses $H_m=O(m p_m)$ in the notation of (G7) and $\mu_m-\mu=O(p_m)$.

In fact for each integer $h\ge2$,
$$
                       E|Y-EY|^h\le C_h (md)^h p_m .              \tag{D13}
$$
On $Y\le 3md$ this follows from the variance. To control the remainder, subdivide the block into $J=\lceil p_m^{-1/2}\rceil$ consecutive pieces of comparable lengths $v\asymp m/J\to\infty$, again using interval costs. Their $L^P$ norms are bounded by $C_P md/J$ and their sum of means is at most $(1+o(1))md$. For $\beta>1$ use unit routes and (G7) with cutoff $v$ on each piece. For $\beta=1$ use (L5)–(L7) and $d_v/d\to1$ uniformly on this range. Indeed
$$
   (H_m-H_v)/H_m\le C\, (L(m)/H_m)(m/v)^{1/2}
                      \le C p_m J^{1/2}\to0,
$$
using the marginal notation and Potter bounds. Auxiliary tests for a piece read only original edges with left vertex in that closed piece. Consequently the alternate pieces in each parity class are independent. For an even integer $P\ge\max(h,4)$ the $P$th centered moment of the sum is at most $C_P(md)^P J^{-P/2}$. Expand each parity class separately. Only lists of indices with each index repeated at least twice survive, giving at most $C_P J^{P/2}$ terms. Use the triangle inequality between the classes. The sum dominates $Y$ by concatenation. When $Y>3md$ the sum of piece costs exceeds its expectation by at least a constant times $Y$. This bounds the omitted $h$th moment by $C_P(md)^h J^{-P/2}$ and proves (D13).

Now apply the same parity expansion to the original blocks. There are $O(1/p_m)$ blocks. A term with $j$ distinct indices in a centered even moment of fixed order $P$ costs at most $C_P(md)^P p_m^j$ by (D13) and independence, and there are at most $C_P p_m^{-j}$ such lists. The summed mean shift is $O(md)$. Since $T_n$ is bounded above by the sum of the block costs, this proves the claimed negative-part moment bound.

For the positive part write $R=n/m$. Equations (D2)–(D3) imply uniformly for $1\le t\le R$
$$
          \Pr(X_n>t)\le C\frac{n p_{\lfloor mt\rfloor}}{mt}
                              \le C_\eta t^{-\beta+\eta}           \tag{D14}
$$
for any fixed small $\eta>0$. For the first bound, a contradicting sequence has a subsequence with bounded $t$, diverging $t=o(R)$, or $t/R$ tending to a positive number. These cases use respectively $n p_m/m\asymp1$, (D3), or (D2) and monotonicity. The second bound is Potter's inequality. Since $X_n\le R$, (D14) gives the needed uniform integrability for (D10).

For $q>\beta$ integrate the tail of $X_n/R$ against $q u^{q-1}$ on $(0,1)$, dividing by $p_n$. On $u\ge1/R$ the probability divided by $p_n$ is bounded by $C_\eta u^{-\beta-\eta}$ by the first bound of (D14) and Potter applied relative to $n$. Choose $\eta<q-\beta$. The omitted lower range and the negative part together cost $O(R^{-q}/p_n)=o(1)$ by the same Potter bound and $n p_m/m\asymp1$. Thus (D2) yields (D12) after integration in $u$.

For $q=\beta$ let
$$
         A_n=\int_1^R t^{\beta-1}
                      \frac{n p_{\lfloor mt\rfloor}}{mt}\,dt
                 \sim \frac{n}{m^\beta}\sum_{j=m}^n j^{\beta-2}p_j .
$$
Here $j^{\beta-1}p_j$ is slowly varying. The sum dominates both end values of that slowly varying sequence by factors tending to infinity, by taking arbitrarily long fixed multiplicative ranges at each end. Thus $A_n\to\infty$, and for each fixed $C>1$ the portions on $[1,C]$ and $[R/C,R]$ are $o(A_n)$. On $C\le t\le R/C$ the ratio of $\Pr(X_n>t)$ to the first upper-bound factor $n p_{\lfloor mt\rfloor}/(mt)$ tends uniformly to $\mathrm B(s+1,\beta)$ in the iterated limit $n\to\infty$, $C\to\infty$. Otherwise a sequence with $t\to\infty$, $t/R\to0$ contradicts (D3). Integrating and using (D14) on the ends gives (D11), since the negative part and the range $0\le t\le1$ have bounded contribution.
