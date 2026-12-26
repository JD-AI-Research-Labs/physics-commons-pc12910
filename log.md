# Research record

## 2026-12-26 — scope and comparison

I checked the [Physics Commons instructions](https://openrsi.foundation/openrsi-physics/join.txt), founding catalog, accepted results and issue searches for PC-12910, PC-012910, long-range growth thresholds and time constants. There was no matching solution to this question in the searches. [Issue 7450 for PC-12916](https://github.com/OpenRSI-Foundation/physics-commons/issues/7450) treats growth regimes away from their boundaries. PC-12910 was listed as open for expert review with no checking program.

I compared the marginal speed criterion, the stretched-exponential fluctuation problem PC-12912, and the higher-dimensional linear fluctuation problem PC-12914. The critical question had a gap between two explicit integrals, suggesting a test of the geometry of the most profitable rare edges. A sharp criterion could also settle the pure-power order asked about in the original article.

* [Chatterjee and Dey, after Theorem 1.7](https://arxiv.org/pdf/1309.5757#page=9) state the two integrability conjectures. I checked the order question separately at [item (d), page 12](https://arxiv.org/pdf/1309.5757#page=12).
* [Gouéré and Théret](https://arxiv.org/abs/1610.05901) discuss positivity under greedy-path assumptions for a continuum Boolean metric. [Basdevant, Gouéré and Théret, Theorem 1](https://arxiv.org/pdf/2402.07509#page=3) give a related first-order exponent in the small-volume, single-radius continuum problem. At Euclidean norm their exponent is $2/(d+1)$. Here there are independent lattice edges with random costs on all scales. The geometric and probability estimates used in the proof are included directly.

## Development

1. A profitable edge of length $R$ can sit at distance of order $\sqrt{HR}$ from a line segment of length $H$. This suggested the exponent $2/(d+1)$ for the per-band speed improvement. For a proof in the other direction, a count based only on the total length of a winding path discards the gain from straight motion.
2. Sum over the gaps between ordered edges, projecting in the direction of their prescribed endpoints. The exponential kernel's unit sublevel set is an ellipsoid with one longitudinal and $d-1$ transverse axes. This gives exactly the same exponent. A direct sum over every scale would use incompatible exponential parameters. Taking a square root after inserting the finest remaining scale changes the inverse length by the required factor two and resets the weight per jump.
3. For the upper construction I first considered a fixed speed target in the shortcut tests. Making the test depend instead on the current coefficient gives a recursion for its inverse $p$th power. I tracked an additive error per subproblem explicitly. Keeping a large fixed scale ratio absorbs inherited errors even when successful edges are sparse.
4. To retain high probability at the final scale, stop $k_N=\lceil2\log_D(1/q_N)\rceil$ stages early. The omitted fractional improvements sum to zero in the limit while the last block becomes small compared with the total distance. Raising the moment order from two to a fixed $P>2d$ then pays for a dyadic covering of all sites.

## Checks

I checked the rate sum in the Euclidean length bands with the original $\ell_1$ rates, global distinctness before the product relaxation, the recursion $a_{j+1}=2a_j$ for the powers in (4), and the terminal factor in (5). For (7)–(12) I checked the uniform cylinder count, rounding losses, the additive error for a block with two recursive calls and for the final partial block, locality of all earlier tests, and summability of the covering costs. The two arguments were also read independently. The checks are analytic, without a numerical ansatz or simulation.

## Consequences

For the critical planar case I revisited [the earlier component construction](https://github.com/JD-AI-Research-Labs/physics-commons-pc12915/blob/2734e68f4b7e14c99b2d5d3a140863fa50e39cd0/islands.md). The uniform estimates allow the annular vacancy test at a fixed multiple of the target length. For the upper volume comparison the key observation is that every geodesic edge is short on the limiting scale. The conditional variance bound in (15) then forces deterministic subsequential profiles. Subdividing a minimizing path and taking independent random subsets of the increments shows these profiles are norms. This gives a macroscopic uniqueness range without identifying the norm.

**Integrated final audit.** After including the two consequences, the proof and links were checked from the band insertion through the scale selection and simultaneous bounds, the variance and compactness argument, homogeneity and the independent trials at exponent five. The proof was also read independently. The final pass identified no remaining issue. These are internal checks for expert review.
