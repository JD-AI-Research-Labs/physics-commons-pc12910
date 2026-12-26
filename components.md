# A consequence for planar component counts at exponent five

Take $d=2$, $r(k)=k^{-5}$ and $R(t)=t(\log t)^{3/2}$. Let $B_t$ be the set reached by time $t$ and $N_t(m)$ the number of its components containing at least $m$ sites, where connectivity uses only lattice nearest neighbors. This is the critical case of [PC-12915](https://openrsi.foundation/openrsi-physics/#commons/p/PC-12915). We obtain the following consequences for integer $m=m(t)\to\infty$.

1. For $m=o(t^2)$ we have $N_t(m)\to\infty$ in probability. In fact for some fixed $c>0$ the count is at least $c t/\sqrt m$ with probability tending to one.
2. If $m\le C t^2$ for a fixed $C$, every fixed $j$ has $\liminf_{t\to\infty}\Pr(N_t(m)\ge j)>0$.
3. With probability tending to one a single component contains all but $o(R(t)^2)$ sites of $B_t$, whose size lies between fixed positive multiples of $R(t)^2$. In particular there are constants $0<c_*<C_*$ such that for any fixed $a>0$, whenever $aR(t)^2\le m\le c_*R(t)^2$ the count equals one with probability tending to one. For $m>C_*R(t)^2$ it is zero with probability tending to one.

The intermediate range $t^2\ll m\ll t^2(\log t)^3$ is left open.

## 1. The large component

Here $g(r)\asymp r/(\log r)^{3/2}$ at large $r$ and $t/g(R(t))\to b=(\log 2)^{-3/2}$. By [the simultaneous growth bounds](README.md), for fixed suitable $c,C>0$ with probability tending to one $B_t$ contains the Euclidean ball of radius $c R(t)$ and is contained in the ball of radius $C R(t)$ (both intersected with the lattice).

Along a further subsequence of every sequence of times tending to infinity, [the profile theorem (13)](profiles.md) applies with $n=R(t)$. For every fixed $0<\delta<b$, with probability tending to one,
$$
 \{i:\nu(i)\le (b-\delta)R(t)\}
 \subseteq B_t \subseteq
 \{i:\nu(i)\le (b+\delta)R(t)\}.
$$
Use the field convergence on a fixed box containing the outer bounds. By sign symmetry and convexity, reducing the absolute value of any one coordinate preserves membership in a norm ball. The inner set is thus nearest-neighbor connected. The difference between the two lattice counts divided by $R(t)^2$ converges to $4b\delta$ times the area of the $\nu$ unit ball, by Riemann sums for convex bodies. Let $\delta\downarrow0$. This proves that the number of sites outside the largest component divided by $R(t)^2$ tends to zero in probability along the further subsequence and hence along the full limit. The enclosing Euclidean bounds then give assertion 3.

## 2. Vacant circuits at the critical scale

We adapt the [strip construction of our PC-12915 work](https://github.com/JD-AI-Research-Labs/physics-commons-pc12915/blob/2734e68f4b7e14c99b2d5d3a140863fa50e39cd0/islands.md), using the new time scale throughout. Write $Q(z,l)$ for a **maximum-norm** lattice square of radius $l$. We may generate growth with independent Poisson arrows of rate $|u-v|_1^{-5}$ on each ordered pair. An arrow transmits infection from an already infected tail to its head. Indeed exposing an undirected edge time when its first endpoint becomes infected leaves independent exponential residual times from infected to uninfected sites, giving these same transition rates by memorylessness. The total rate is bounded by a constant times the current size, so there is no explosion. The equivalence applies also to finite starting sets and restricted graphs.

Let $l=\lceil\sqrt m\rceil\le C' t$, $s=C_0 g(l)$ with $C_0$ a sufficiently large fixed constant and $D=\lceil K l\rceil$ with $K$ sufficiently large after $C_0$. Then $s=o(t)$. Restart from $A=B_{t-s}$, conditional on which the future arrows are fresh. Suppose $A\cap Q(z,5D)=\varnothing$. We will keep the circuit at maximum-norm distance $3D$ from $z$ vacant by imposing conditions only on arrows with heads in the annulus of radii $D,5D$ through the remaining time.

The chance of an arrow with such a head and maximum-norm length above $D/4$ is at most $C s/D=o(1)$ by summing rates. Otherwise reaching the circuit would require a chronological path inside the annulus with displacement at least $D$ in maximum norm. Indeed start at the last entrance from either side. Its first site in the annulus is within $D/4+1$ of a rim.

To exclude these internal paths, cover the annulus by a bounded number of squares of radius $h=\lfloor\delta D\rfloor$ with small fixed $\delta>0$. For a given square, the probability of such a path starting there is at most that of reaching Euclidean distance $D/2$ from its center by time $s$ from the entire square, using unrestricted growth. In turn, start at just the center an extra $C_1 g(h)$ units of time earlier with independent arrows. By [the filling estimate](upper.md#5-filling-a-whole-ball) at radius $2h$, for fixed large $C_1$ this has filled the square by the start of the window with probability tending to one. The total growth through the window stays within radius $D/2$ with probability tending to one by [the exit bound](lower.md#3-exiting-a-large-ball). Indeed $C_1 g(h)+s$ is below the lower time bound at radius $D/2$ if $\delta$ is small and then $K$ large by regular variation. Hence the internal path event has probability $o(1)$ for each square. This comparison only bounds the probability. The actual tests use **only** heads in the annulus. They imply vacancy with probability tending to one even if every site outside the annulus had been infected from the restart.

## 3. Trials in disjoint strips

With probability tending to one $A$ contains $Q(0,cR(t))$ for some small fixed $c>0$ by the simultaneous bounds. Take integer ordinates $y_j$ spaced by $60D+1$ in this square's vertical range. For each one choose a rightmost site $x$ of $A$ among rows within distance $20D$ of $y_j$, with fixed tie breaking, and set $z=(x_1+9D,y_j)$. Then $Q(z,5D)$ is initially empty, and $9D\le |x-z|_\infty\le20D$.

In the first third of the window require $Q(x,l)$ filled from $x$ using only arrows internal to $Q(x,4l)$. In the middle third require an arrow from $Q(x,l)$ to $Q(z,l)$. From its first such head, in the last third fill $Q(z,l)$ using only arrows internal to $Q(z,8l)$. The two filling steps have success probabilities tending to one by the internal-ball bound at radii $2l$ and $3l$ about their respective sources, taking $C_0$ large enough. This holds uniformly over the location of the middle arrow's head. Its probability of existence is at least
$$
 1-\exp(-c s l^4 D^{-5})\ge c'(\log l)^{-3/2}
$$
by the number and distances of the ordered pairs. The requirements are in separate time intervals, and none of their heads is in the guard annulus. With the circuit test they yield a component of size at least $l^2$ inside that circuit, with conditional probability at least $c''(\log l)^{-3/2}$.

All tested heads are within $30D$ rows of their assigned ordinate. The trials therefore use independent inputs conditional on $A$, and the successful components are distinct. There are at least $c R(t)/l$ trials, a number tending to infinity. The product of the count and the success lower bound is at least
$$
 c\frac{t}{l}\left(\frac{\log t}{\log l}\right)^{3/2}.
$$
For $l=o(t)$ it diverges and is at least $c t/l$, giving assertion 1 by the binomial lower-tail estimate. For $l\le C't$ it stays bounded away from zero. Dividing the trials into $j$ disjoint batches gives a fixed positive lower bound for at least one success in every batch. This proves assertion 2.
