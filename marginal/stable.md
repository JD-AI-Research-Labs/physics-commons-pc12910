# A stable fluctuation law at the one-dimensional boundary

Use the model and deterministic $\mu_j$ in [the interval estimates](line.md). Put $c_j=\mu_j^s L(j)/(s+1)$, and for $n\ge1$ put
$$
     m=m(n)=\min\{j\ge1:j\ge n c_j\},\qquad a_n=m\mu_m .
$$
Here $c_j\asymp q_j$, so $c_j\to0$. Since $c_j$ is slowly varying by (L2)–(L3), $m\to\infty$ and
$$
                  m\sim n c_m,\qquad m=o(n) .                     \tag{S1}
$$
This follows by comparing $m$ and $m-1$ in the definition. It does not require monotone $c_j$.

For $r\ge0$ the finite-dimensional distributions satisfy
$$
         \left(\frac{T(0,\lfloor nr\rfloor)-\lfloor nr\rfloor\mu_m}{a_n}
                  \right)_{r\ge0}
                    \ \Longrightarrow\ (Z_r)_{r\ge0}.             \tag{S2}
$$
The limit is a Lévy process with only negative jumps and stability index one. Its centering convention is fixed by
$$
 \log E e^{i\lambda Z_r}
  = r \int_{0<z<y<\infty}
      [e^{-i\lambda(y-z)}-1+i\lambda(y-z)\mathbf{1}_{\{y\le1\}}]\,
                   s(s+1)y^{-s-2}z^{s-1}\,dy\,dz .              \tag{S3}
$$
In particular the law at $r=1$ is nondegenerate. Centering in (S2) uses the interval time constant at the specified cutoff. We give more about centering by the mean below.

## 1. Truncation errors

Fix $r>0$ and write $N=\lfloor n r\rfloor$. For $0<\epsilon<1<A$ fix cutoffs $b=\lfloor\epsilon m\rfloor$ and $M=\lfloor A m\rfloor$. In all limits with fixed $\epsilon,A$ we can assume $1\le b<m<M<N$. The estimates (L6)–(L8) imply
$$
    \limsup_n E\left[\left(\frac{D_b(0,N)-N\mu_b}{a_n}\right)^2\right]
                    \le C r\epsilon.                             \tag{S4}
$$
Indeed the mean error is $O(b h_b q_b)=o(a_n)$ and the variance is at most $C N b h_b^2 q_b$. Divide by $m^2\mu_m^2$ and use $n q_m/m=O(1)$ and the slow variation of $h,q$. The constant in (S4) is independent of fixed $\epsilon$. Also
$$
                \frac{N(\mu_b-\mu_m)}{a_n}\longrightarrow
                               r\log(1/\epsilon),                 \tag{S5}
$$
by (L10)–(L12). On this multiplicative band the leading term per length is asymptotic to $\mu_m c_m/j$ uniformly off the reserve. The reserve contains only $O(\sqrt m)$ lengths and the bound there is $O_\epsilon(\mu_m c_m/m)$.

For every fixed $u>0$,
$$
      \limsup_n \Pr(D_M(0,N)-T(0,N)>u a_n)\le C r/A.              \tag{S6}
$$
Exclude original edges of length exceeding $N$ as in (L14), using $D_N(0,N)\le C N h_N$ with high probability. More precisely $D_M(0,N)\le C N h_N$ with high probability as well. To see the latter, (L7)–(L8) give $D_M(0,N)/(N\mu_M)\to1$ in probability. Also $h_M/h_N\to1$. Indeed the uniform Potter bound gives
$$
       \frac{H_N-H_M}{H_M}
         \le C q_M (N/M)^{1/2}=o(1)
$$
by (S1). Thus no original path costing less than $D_M(0,N)$ can use a longer edge meeting the interval, after the modification in §5 of the interval estimates. For lengths $M<j\le N$ the probability of any eligible edge with interval meeting $[0,N]$ is at most
$$
                    C N\sum_{j>M} q_j/j^2\le C N q_M/M ,
$$
whose upper limit is at most $C r/A$. The endpoint corrections $B_M(0)+B_M(N)$ in (L13) are $o_P(a_n)$ by (L6). This proves (S6).

## 2. A finite band of jumps

For edges $e=(x,x+j)$ with $0\le x<x+j\le N$ and $b<j\le M$ put
$$
          G_e=(\mu_m j-\tau_e)_+ .
$$
We claim that for fixed $\epsilon,A$,
$$
       D_b(0,N)-D_M(0,N)=\sum_{e\ \mathrm{nonreserved}}G_e+o_P(a_n),
                                                                    \tag{S7}
$$
where the sum is over the stated band. We check both directions because the old metric and an optimal selection of jumps may be dependent.

An optimal walk for $D_M$ can be converted into one for $D_b$ at extra cost at most $\sum_e(D_b(x,x+j)-\tau_e)_+$. For a reserved edge use the starred distance omitting its auxiliary family. This starred distance has every fixed $L^P$ norm bounded by $C_{\epsilon,A,P} a_n$, by subdividing into boundedly many intervals and applying (L5). Thus the reserved contribution has expectation at most $C_{\epsilon,A} N\sqrt m\, a_n q_m/m^2=o(a_n)$ by (L4). For nonreserved $e$ write $D_e=D_b(x,x+j)$. It is independent of $\tau_e$, and
$$
 \begin{aligned}
 E\big| (D_e-\tau_e)_+-G_e\big|
 &\le E\big[|D_e-\mu_m j| F_j(D_e\vee\mu_m j)\big]\\
 &=o(a_n q_m/m^2)
 \end{aligned}
$$
uniformly on the band by (L4), (L9), slow variation and Hölder's inequality. There are $O_A(Nm)$ terms, proving the upper bound in (S7).

Conversely, select all nonreserved edges with $G_e>0$. Each has probability at most $C_{\epsilon,A}q_m/m^2$ and the expected count is bounded for fixed $\epsilon,A,r$. Given one selection, the expected number of other selected edges with overlapping interiors is $O_{\epsilon,A}(q_m)$, by the $O_A(m^2)$ possible pairs of endpoints and independence. Hence with probability tending to one the selected interiors are disjoint.

On disjointness, split $[0,N]$ into the selected intervals and the intervening gaps. Sum $D_b$ over all the pieces. The excess over $D_b(0,N)$ is nonnegative, with conditional expectation bounded by $\delta_b$ times the number of cuts by summing the cut corrections from §3 of [the interval estimates](line.md). The positions are independent of the old interval distances and cut costs, since selection uses only nonreserved edges beyond $b$. The excess is $o_P(a_n)$ by (L6). Replace the selected pieces by the direct edges. The changes equal $-G_e$ up to errors bounded in sum by $\sum_{e:\,G_e>0}|D_e-\mu_m j|$, with expectation $o(a_n)$ by independence and (L9). This route proves the remaining bound in (S7).

## 3. Limit of the jump process

For $e=(x,x+j)$ in the sum of (S7), use coordinates
$$
                     (w,y,z)=(x/n,\ j/m,\ \tau_e/a_n).
$$
The points with $0<z<y$ converge on this fixed band to a Poisson process with intensity
$$
    dw\,\nu(dy,dz),\qquad
    \nu(dy,dz)=s(s+1)y^{-s-2}z^{s-1}\,dy\,dz,
        \quad \epsilon<y\le A,\quad 0<z<y.                        \tag{S8}
$$
Indeed uniformly for $j/m$ in the band and $0<t\le A$,
$$
               nm F_j(a_n t)\sim(s+1)(j/m)^{-s-2}t^s
$$
by (S1) and the tail assumption. The lattice Riemann sums thus converge on rectangles in these coordinates, including those reaching $z=0$, with a vanishing fraction of lengths omitted by the reserve. The largest individual probability tends to zero, so independence yields the Poisson law by multiplication of generating functions on disjoint rectangles. Boundaries such as $z=y$ have zero limiting measure. The missing starting positions with $x+j>N$ within distance $O_A(m)$ of $N$ have expected count $o(1)$ when the mark restriction $z<y$ is imposed. These observations apply simultaneously for finitely many $r$ using the same edge array.

Now (S4)–(S7) give, up to errors vanishing as $\epsilon\downarrow0$ and $A\uparrow\infty$ after the $n$ limit, the process
$$
    r\log(1/\epsilon)-
    \sum_{w\le r,\,\epsilon<y\le A}(y-z)
$$
over (S8) with $w\ge0$. This uses continuity of the finite sums off null boundary sets. Direct integration gives
$$
    \int_{\epsilon<y\le1}(y-z)\,d\nu=\log(1/\epsilon),\qquad
    \int_{y\le\epsilon}(y-z)^2\,d\nu=O(\epsilon),\qquad
    \nu(y>A)=(s+1)/A .
$$
The compensated small jumps converge in $L^2$ at each time and the omitted large jumps have vanishing probability on bounded time intervals. Taking limits gives (S2)–(S3), for example by testing bounded Lipschitz functions of each finite list of times. The independent stationary increments come from disjoint $w$ intervals. The image of $\nu$ under $u=y-z$ has density
$$
      s(s+1)\int_u^\infty y^{-s-2}(y-u)^{s-1}\,dy=u^{-2},
            \qquad u>0 .
$$
Changing the compensation from $y\le1$ to $u\le1$ adds only a finite deterministic drift because $\nu(y>1)<\infty$. This is precisely a spectrally negative stable law of index one.

## 4. Why the expectation is a different center

At $r=1$ the mean lies many fluctuation scales below the typical center. Specifically,
$$
  E T(0,n)=n\mu_n+O(n h_n q_n),\qquad
  \frac{n\mu_m-E T(0,n)}{a_n}\sim
       \frac1{L(m)}\sum_{m<j\le n}\frac{L(j)}j\longrightarrow\infty .
                                                                    \tag{S9}
$$
In the pure power case $L=1$ the equivalent on the right is asymptotic to $\log\log n$. In particular centering at the mean and dividing by $a_n$ sends the variables to $+\infty$ in probability.

For the first assertion use (L6), (L7), (L13) at $m=n$ in that estimate. If the bound (L13) fails for the unrestricted distance, some original edge with interval meeting $[0,n]$ and length $j>n$ has time below $D_n(0,n)$. Its contribution to the bound on the expected deficit $D_n(0,n)-T(0,n)$ is at most
$$
     E[D_n^*(0,n) F_j(D_n^*(0,n))]
             \le C (n h_n)^{s+1} L(j)/j^{s+2} .
$$
Here we have removed the relevant auxiliary family when necessary, so the starred cost is independent of that edge and still satisfies (L5). Sum over the at most $n+j+1$ starts and then all $j>n$.

For the second assertion, $H_m\sim H_n$ by the Potter estimate of §1, and $\mu_n\sim\mu_m$. The sum in (S9) dominates both $L(m)$ and $L(n)$ by factors tending to infinity. Indeed use any fixed multiplicative range at either end, then increase that range. The reserved part is $O(L(m)/\sqrt m)$. Hence by (L10)–(L12),
$$
      \mu_m-\mu_n\sim\frac{\mu_m^{s+1}}{s+1}
                          \sum_{m<j\le n}\frac{L(j)}j .
$$
The mean error just bounded is negligible relative to $n(\mu_m-\mu_n)$. Use (S1) to obtain (S9). For $L=1$, (L2) and (S1) give $m\sim n/(s\log n)$, which yields the stated example.
