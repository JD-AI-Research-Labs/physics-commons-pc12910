# Upper bound by repeated geometric shortcuts

Use Euclidean distance $|\cdot|$, the original $\ell_1$ rates and $p=2/(d+1)$ as in [the lower bound](lower.md). We construct explicit random walks from $x$ to $y$ with decreasing cost per Euclidean length. An additive error for each call to the construction must be kept small on the next scale. We track it in $L^P$ for a fixed integer $P>2d$ to obtain a uniform high-probability bound as well.

## 1. One opportunity for a shortcut

Let $R$ be large, $a>0$, and put
$$
 q=\min(1,(a L(R))^p),\qquad H=1000 R/q .
$$
For any two lattice points $x,y$ with $s=|y-x|\in[H-2\sqrt d,H+2\sqrt d]$, with probability at least a constant $\rho>0$ there is an edge from $u$ to $v$ with
$$
 R\le |v-u|<2R,\qquad
 |u-x|+|y-v|\le s-R,\qquad
 \tau_{\{u,v\}}\le a R/8. \tag{7}
$$
This event can use only edges of the indicated lengths inside distance $3H$ of $x$. The constants and lower threshold on $R$ are independent of $a,H$ and direction.

Use the unit direction of $y-x$ as longitudinal axis. Take $u-x$ with longitudinal component in $[0.4s,0.5s]$ and transverse norm at most $\sqrt{HR}/100$. Take $v-u$ with longitudinal component in $[1.25R,1.5R]$ and transverse norm at most $R/20$. These give the required lengths. Indeed both positive longitudinal components of $u-x$ and $y-v$ are at least $H/3$ for large $R$, and both transverse norms are at most $\sqrt{HR}/50$. The total error in replacing these lengths by their projections is below $R/10$, using $\sqrt{t^2+h^2}\le t+h^2/(2t)$ for $t>0$. This saves more than $R$.

There are at least $c H(HR)^{(d-1)/2} R^d$ eligible pairs. The lattice count follows by shrinking the two cylinders for $u-x$ and $v-u$ by a fixed Euclidean margin $\sqrt d$ and rounding every point in the shrunken sets to a lattice point. The volumes remain comparable and the rounding cells have volume one. In dimension one only the longitudinal intervals are used. The forward orientation counts no unordered edge twice. Every rate is at least $cR^{-(2d+1)}L(R)$ by $|v-u|_1\le 2\sqrt d\, R$, monotonicity and slow variation at this fixed multiple. Thus the negative log probability of no eligible edge meeting the time bound is at least
$$
 c\, a L(R)(H/R)^{(d+1)/2}\ge c'>0 .
$$
This proves (7). Whenever the test succeeds choose a successful edge by deterministic order using only that band.

## 2. Iterating the improvement

Let $\gamma=\rho/(2P)$, choose a fixed power of two $D>32/\gamma$, and set $R_j=D^j$. Start at a fixed large $j_0$ so §1 applies at every scale used, $2\sqrt d\le\gamma R_j/4$, and $L(R_{j+1})^p/L(R_j)^p\le2$. Put $a_{j_0-1}=\sqrt d\,(P!)^{1/P}/r(1)$ and $b_{j_0-1}=0$. At stage $j\ge j_0$ use
$$
 \begin{aligned}
 q_j&=\min(1,(a_{j-1}L(R_j))^p),& H_j&=1000 R_j/q_j,\\
 a_j&=a_{j-1}(1-\gamma R_j/(2H_j)),& b_j&=2 a_j R_j .
 \end{aligned}
$$
In particular $a_j\ge a_{j-1}/2$ and $H_{j+1}\ge (D/2)H_j$.

For every pair $x,y$ we construct a finite walk of cost $C_j(x,y)$ using only nearest-neighbor edges and bands $[R_i,2R_i)$ through stage $j$, with
$$
 \|C_j(x,y)\|_P\le a_j |y-x|+b_j . \tag{8}
$$
At the initial stage $j_0-1$ use a shortest coordinate path. The exponential nearest-neighbor times have $P$th moment $P!/r(1)^P$. Thus (8) holds by the triangle inequality for $L^P$ and $|y-x|_1\le\sqrt d\,|y-x|$.

Given the result through stage $j-1$, write $a=a_{j-1}$, $b=b_{j-1}$, $R=R_j$ and $H=H_j$. Divide the straight segment of Euclidean length $l=|y-x|$ into $\lfloor l/H\rfloor$ full blocks of length $H$ and a remainder. Round the division points to lattice sites. In each full block of rounded length $s$ test (7). On success, use the previous stage to get to the tail and from the head to the end of the block, crossing the selected edge in between. On failure, use the previous stage on the whole block. On the remainder always use the previous stage. Costs add even for a walk that repeats some edges.

Conditional on the current-band observations, the endpoints of the calls are fixed and all earlier bands retain their laws. With $I$ the success indicator in a given full block, (8) at the preceding stage and the triangle inequality give conditional $L^P$ norm at most
$$
 a(s-\tfrac78 R I)+2b .
$$
Since $\Pr(I=1)\ge\rho$ and $s\ge R$, we have $\|s-\tfrac78 R I\|_P\le s-\gamma R$. Indeed $(1-u)^P\le1-u$ for $u\in[0,1]$ gives a bound of $s^P(1-7\rho R/(8s))$ on the moment, and $(1-v)^{1/P}\le 1-v/P$ gives the norm bound. The unconditional block norm is therefore at most
$$
 a(s-\gamma R)+2b\le a(H-\gamma R/2). \tag{9}
$$
Here $2b\le 4a R/D$ and we used the rounding allowance in the choice of $j_0$. No independence between the calls or the blocks has been assumed.

The rounded remainder has length at most $l-\lfloor l/H\rfloor H+2\sqrt d$. Summing the block norms and its norm gives
$$
 \|C_j(x,y)\|_P\le
 a\left(l-\tfrac{\gamma}2 R\lfloor l/H\rfloor+2\sqrt d\right)+b
 \le a_j l + a(\gamma R/2+2\sqrt d)+b
 \le a_j l+b_j .
$$
The last step uses $b\le 2a R/D$ and $b_j\ge aR$. This proves (8), including when the segment has no full block.

## 3. Size of the coefficients

Write $A_j=a_j^{-p}$, $B_j=L(R_j)^p$ and $\kappa=\gamma/2000$. Then
$$
 q_j=\min(1,B_j/A_{j-1}),\qquad
 A_j=A_{j-1}(1-\kappa q_j)^{-p}.
$$
We have $B_{j+1}/B_j\to1$. In fact $B_j/A_{j-1}\to0$. To see this, for any fixed $0<\delta<1$ the successive ratio of $B_j/A_{j-1}$ is
$$
 (B_{j+1}/B_j)(1-\kappa q_j)^p.
$$
For large $j$ this is bounded by a constant strictly below one whenever $B_j/A_{j-1}\ge\delta$, and is always at most two. Therefore the sequence eventually drops below $\delta$ and thereafter stays below $2\delta$. This proves the claim.

Thus eventually $q_j=B_j/A_{j-1}$ and $q_{j+1}/q_j\to1$. By the mean value theorem $A_j-A_{j-1}$ is then bounded above and below by fixed positive multiples of $B_j$. We conclude that
$$
 A_N\asymp 1+\sum_{j=j_0}^N B_j\asymp S(n),
 \qquad N=\lfloor\log_D n\rfloor . \tag{10}
$$
In the last comparison each fixed block of $\log_2 D$ consecutive dyadic values of $L$ is comparable to the first value, by slow variation. All constants are independent of $n$.

## 4. Many blocks and concentration

We select a slightly earlier stage than $N$ to make the individual blocks short compared with $n$. Put
$$
 k_N=\lceil 2\log_D(1/q_N)\rceil,\qquad j=N-k_N.
$$
Since $q_N\to0$ and $q_{i+1}/q_i\to1$, we have $k_N\to\infty$ and $k_N=o(N)$ by summing the log ratios. Uniformly for $j\le i\le N$ we have $\log q_i=\log q_N+o(k_N)$, by the same ratios. Hence
$$
 \frac{H_j}{n}\le 1000 D^{-k_N}/q_j\to0,\qquad
 \sum_{i=j}^N q_i\to0,\qquad a_j/a_N\to1. \tag{11}
$$
For the second assertion use $(k_N+1)q_N^{1+o(1)}\to0$. The last follows by multiplying $1-\kappa q_i$.

The full-block costs at stage $j$ have finite dependence range in the block index, uniformly in $j$. Here is a locality check. For a call at any stage $i\ge j_0$ all its current tests and the straight segments between the endpoints of its recursive calls are within $C_d H_i$ of the segment being processed. Indeed the rounded block endpoints have bounded error, the tests use the stated cylinders, and each recursive segment is within a single block's $O(H_i)$ neighborhood. The last coordinate paths have endpoints at distance at most $C_d H_{j_0}$, since they arise from full blocks or a remainder at stage $j_0$. They can also be taken inside such a neighborhood. Summing the successive allowances gives $C'_d H_j$ since $H_{i+1}/H_i\ge D/2$. In particular each full-block cost is determined by edges with both endpoints within $C''_d H_j$ of its own starting point. The rules use only local, deterministic tie choices. Initial points of sufficiently separated blocks are farther apart than twice this radius.

Take endpoints at Euclidean distance $n$. Write $m=\lfloor n/H_j\rfloor\to\infty$. Each full-block cost has $L^2$ norm at most $a_j H_j$ by (9). The variance of their sum is at most $C m a_j^2 H_j^2$ by finite dependence and Cauchy–Schwarz. The remainder has $L^2$ norm at most $C a_j H_j$ by (8) at stage $j-1$. Consequently the total walk cost is at most $2 a_j n$ with probability tending to one by Chebyshev and Markov. Equations (10)–(11) give the required upper bound $C n S(n)^{-1/p}$ uniformly for prescribed pairs at distance $n$. The same order bounds the $L^P$ norm by (8). All choices are deterministic functions of the law and the scale.

## 5. Filling a whole ball

Write $g(n)=n S(n)^{-1/p}$ for $n\ge1$. We show that with probability tending to one **every** lattice point in the Euclidean radius-$n$ ball about zero can be reached from zero by time $C g(n)$ using only vertices of the radius-$2n$ ball.

For endpoints at distance $l\ge1$, use the construction of §4 with $n$ there replaced by $l$, using a coordinate path at bounded distances. It yields walks with $L^P$ cost norm at most $C g(l)$ and cost at most $C g(l)$ with probability tending to one as $l\to\infty$, uniformly in the chosen endpoints. These walks stay within $o(l)$ of the segment for large $l$ by the locality check and (11), with a deterministic bounded allowance for bounded $l$. Thus all walks below between points of the radius-$n$ ball lie in the radius-$2n$ ball for sufficiently large $n$. Coincident points cost zero.

We have
$$
 g(l)/g(n)\le C(l/n)^{1/2}\quad(1\le l\le 2n). \tag{12}
$$
Indeed $S(2^{i+1})/S(2^i)\to1$ since $L_i^p/S(2^i)\to0$ as in (6). From some index on the ratio is at most $2^{p/2}$. Multiplying these bounds and absorbing finitely many early terms gives $S(n)/S(l)\le C(n/l)^{p/2}$ when $l\le n$. For $l>n$ use monotonicity of $S$.

Subdivide $[-2n,2n)^d$ dyadically. At level $i$ there are at most $2^{di}$ occupied cells, meaning cells meeting the lattice points of the radius-$n$ ball. In each occupied cell choose one such point by a deterministic rule. Stop when cells have side below one. For each representative at level $i\ge1$ construct the walk to its parent representative. Their distance is at most $C_d n2^{-i}$. By (12) the expected maximum cost at level $i$ is at most
$$
 C\,g(n)2^{-i/2}2^{di/P},
$$
using the $P$th moments, with no independence needed. The sum after level $I$ has mean at most $C g(n)2^{-I(1/2-d/P)}$.

For each fixed $I$ connect zero directly by the §4 construction to all representatives at level $I$. With probability tending to one, all those costs are at most $C' g(n)$ for a constant independent of $I$. For any one of these finitely many pairs this follows from §4 and (12) if the distance tends to infinity, and from the moment bound if the distance stays bounded. These cases suffice by subsequences. Follow the remaining links in reverse order of traversal from parents to children. The probability of needing more than $(C'+1)g(n)$ time for any target has upper limit at most $C 2^{-I(1/2-d/P)}$ by Markov's inequality. Sending $I\to\infty$ proves the assertion.
