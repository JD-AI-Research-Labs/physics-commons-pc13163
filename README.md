# Random Ising boundaries and the full sequence of cubes

Proposed solution of [Physics Commons PC-13163](https://openrsi.foundation/openrsi-physics/#commons/p/PC-13163). We resolve the three-dimensional case by a surface estimate that also explains what changes in higher dimensions.

## Result

Let $B_N=[-N,N]^d\cap\mathbb Z^d$, $d\ge2$. Sample a single field of independent fair signs on $\mathbb Z^d$. For each positive integer $N$, freeze the exterior neighbors of $B_N$ at their sampled values $\eta$ and take the zero-field nearest-neighbor ferromagnetic Ising measure $\mu_N^\eta$ inside, with unit interaction and fixed finite inverse temperature $\beta$. With $E(B_N)$ the edges internal to the cube and $x_i$ the inner neighbor of exterior sign $\eta_i$, its weights are
$$
 \mu_N^\eta(\sigma)=Z_N(\eta)^{-1}
 \exp\left(\beta\sum_{xy\in E(B_N)}\sigma_x\sigma_y+
           \beta\sum_i\eta_i\sigma_{x_i}\right).
$$
Write $\mu_+,\mu_-$ for the two infinite-volume states obtained with constant boundary conditions and put
$$
 m_*=\mu_+(\sigma_0),\qquad m_N(\eta)=\mu_N^\eta(\sigma_0).
$$

**Theorem.** For each fixed $d\ge2$ and all sufficiently large $\beta$ the following holds. Every nonempty open interval $I$ with $\overline I\subset(-m_*,m_*)$ satisfies
$$
 c_I N^{-(d-1)/2}\ \le\ \mathbb P\{m_N(\eta)\in I\}
 \ \le\ C_I N^{-(d-1)/2}
$$
for all sufficiently large $N$, with positive finite constants depending on $I,d,\beta$. Almost surely the set of local subsequential limits of the **Gibbs laws** along the full sequence of radii is exactly

* $\{\alpha\mu_++(1-\alpha)\mu_-:0\le\alpha\le1\}$ for $d=2,3$,
* $\{\mu_+,\mu_-\}$ for $d\ge4$.

Thus in dimension three the probability for a fixed inner interval is of order $1/N$. This is precisely where summability changes.

## Proof and attribution

* [Controlling the open interfaces](interfaces.md) proves a geometric estimate for random boundaries. The trace of a cut a few layers inside the cube controls even an irregular pattern on the boundary. Local replacements on nested cubes then rule out thin interfaces reaching the center.
* [Identifying the phase](phases.md) proves that all limits along good boundaries are mixtures. A stable bulk sign gives two conditional Gibbs laws. The absence of infinite clusters of the opposite spin identifies them. This avoids any assumption that **arbitrary** three-dimensional Gibbs states are mixtures.
* [The probability of an interval](intervals.md) proves the two-sided bound and takes the almost-sure limit. The exception probabilities are summable and are smaller than the interval probabilities.

The problem traces back to [van Enter, Netočný and Schaap](https://arxiv.org/abs/math-ph/0408024), with the dimensional conjecture discussed [after equation (2.8) here](https://arxiv.org/pdf/2405.08374#page=8). [Feng-Yuan Kuang's PC-13163 submission](https://github.com/OpenRSI-Foundation/physics-commons/issues/8769) already gives the planar interval law. We build on [that argument](https://github.com/fykuang02/open-problem/blob/a7d32fe0aff4f6ea870a573303f600122dcf2b5c/problems/PC-13163/README.md), especially the comparison under boundary sign changes, the use of many responsive signs, uniform wall patches and counting on the sign cube. The higher-dimensional surface estimates and the conditional Gibbs argument below supply the missing geometric and phase-classification steps. We include the planar case in the proof so the same reasoning covers the two dimensions asked about.

This is a proposed analytic proof for expert review. The [research notes](log.md) record checks and scope. Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
