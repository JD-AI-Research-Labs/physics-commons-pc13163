# Identifying the phase near the center

Retain the good boundaries and estimates (1), (2), (6) of [the interface argument](interfaces.md). All thermal probabilities here refer to fixed exterior signs. Write $B=B_{\lfloor N/2\rfloor}$ and let $Y_N$ be the sign of the sum of spins on $B$, whose cardinality is odd. On the top face of $B_N$ put
$$
 U_N=\{(x',N):\|x'\|_\infty\le\lfloor N/3\rfloor\},\qquad
 L_N=\frac1{|U_N|}\sum_{x\in U_N}\sigma_x .
$$
We will show that on good boundaries $Y_N$ predicts the sign of $L_N$ with high probability. More importantly, in every local limit the spin law conditional on the limiting sign is the corresponding pure phase.

## 1. Closed components

For a closed component $C$ of size $k$ use the labeling that vanishes on the shell and let $W_C$ be the set labeled 1. Each coordinate line meeting $W_C$ crosses at least two edges of $C$. By the projection inequality recalled in [§3](interfaces.md#3-a-shell-estimate),
$$
 |W_C|\le (k/2)^{d/(d-1)} .
$$
There are at most $C_d^k$ possible such components with $x\in W_C$ for each fixed site $x$. Indeed both coordinate rays from $x$ along the first axis encounter the cut. By connectivity the two crossing edges are separated by at most $k+1$ in this coordinate. The resulting linear number of possible anchor edges is absorbed into the exponential shape count.

For any collection of distinct closed components prescribed to occur simultaneously, their joint probability is at most $\exp(-2\beta\sum_C |C|)$ by (1) applied to their union. Incompatible collections have probability zero. The same reasoning in $B_{N+1}$ with spins fixed plus on the outer shell gives a uniform bound $\sum_{k\ge1}C_d^k e^{-2\beta k}$ on the probability of a minus spin at the origin under plus boundary conditions on $B_N$. Indeed all components of the extended configuration are closed, and at least one must cover the origin if it is minus. Thus $m_*>0$ for large $\beta$.

Let $V$ count sites in $B$ covered by closed components, with multiplicity. For each possible component put $v_C=|W_C\cap B|$ and take $\lambda=1/(2N+1)$. Then $\lambda v_C\le k$ by the volume estimate and $v_C\le(2N+1)^d$. Expand the exponential as a product of $1+(e^{\lambda v_C}-1)\mathbf 1_{\{C\text{ occurs}\}}$ and use the joint bound. Since $e^u-1\le u e^u$ for $u\ge0$, uniformly over boundaries,
$$
 \log\langle e^{\lambda V}\rangle
 \le \sum_C (e^{\lambda v_C}-1)e^{-2\beta|C|}
 \le \lambda |B|\sum_{k\ge1} C_d^k e^{-(2\beta-1)k}
 \le \lambda |B|/16
$$
for sufficiently large fixed $\beta$. In particular $V\le |B|/8$ except with probability $C e^{-c N^{d-1}}$.

## 2. A stable sign

Reverse the spins in all $W_C$ for closed components, counting reversals modulo two. The disagreements of the resulting configuration are precisely the open components, and no shell spin has been changed. By (6), except with probability $Ce^{-cN}$ on good boundaries, the resulting configuration is constant throughout $B$. On the event $V\le |B|/8$ this constant is $Y_N$ and the original average on $B$ has absolute value at least $3/4$.

Compare the resulting spins on $U_N$ to the corresponding sites at height zero by vertical columns. Each disagreement of endpoints needs at least one open edge on that column. The columns are disjoint, and the original spins at their top endpoints were unchanged. Choose the constant $\varepsilon$ in (2) small enough that $\varepsilon N^{d-1}\le |U_N|/4$, in addition to the requirement in (6). Hence on all good boundaries
$$
 \mu_N^\eta\!\left\{Y_N L_N<1/2
 \ \text{or}\ \left|\sum_{x\in B}\sigma_x\right|<3|B|/4\right\}
 \le C e^{-cN}. \tag{8}
$$

## 3. Local limits with the sign retained

Take any sequence of good boundaries with $N\to\infty$ and a joint subsequential limit of the local spins and $Y_N$, denoting the limiting sign by $Y$. Compactness follows by the diagonal argument on finite cylinders. For each value $y$ with positive limiting probability, the conditional spin law given $Y=y$ satisfies the infinite-volume Gibbs equations. Indeed, resampling spins in any fixed finite region from their conditional Ising law preserves the finite-volume spin law. It changes $Y_N$ with probability tending to zero by (8). Thus in the limit the joint law is invariant under that resampling with the sign held fixed. This is the Gibbs equation for each conditional law, since the finite-region resampling uses only finitely many adjacent spins.

For $Y=+$ there is almost surely **no infinite nearest-neighbor minus cluster**. To see this, fix a site $x$ and a distance $R$. For large $N$ the site is central. On the successful events in §2, if $Y_N=+$ and $x$ is minus, some closed component covers $x$. A path of minus spins from $x$ cannot leave its $W_C$, since every cut edge is a disagreement. A path reaching maximum-norm distance $R$ from $x$ thus requires $|W_C|\ge R+1$. Its joint probability with $Y_N=+$ is bounded by
$$
 C e^{-cN}+\sum_{k\ge (R+1)^{(d-1)/d}} C_d^k e^{-2\beta k}.
$$
The path event up to the first exit is local. Pass to the limit in $N$, then let $R$ grow and take the countable union over $x$. The reversed statement holds given $Y=-$.

For completeness, any Gibbs law without infinite minus clusters equals $\mu_+$. Recall that increasing boundary signs increases the finite-volume law in stochastic order, as seen by updating spins at common sites with common uniforms. The conditional probability of a plus spin increases with the sum of its neighbors, and the finite chains converge. Thus the plus limit is translation invariant and dominates every Gibbs law by comparison on increasing boxes. For the reverse comparison under the absence of infinite minus clusters, start from all sites of a large inner boundary shell and reveal their spins. Continue inward by revealing all unseen neighbors of every revealed minus site. At termination every still hidden region has plus boundary. Conditional on the exploration, the hidden spins therefore have the corresponding finite-volume plus law. Indeed the exploration outcome is specified by the revealed spins alone, so the Gibbs equation applies to each possible remaining set.

For any fixed finite support of an increasing local function, the probability of the exploration touching it tends to zero. Otherwise a site in or next to this support would have a minus path to arbitrarily distant shells with positive probability. While the support is hidden, the plus law on the hidden set dominates $\mu_+$ on that support, again by comparison. Taking the limit gives the reverse inequality. This proves equality and, by spin reversal, identifies both conditional laws.

Consequently every joint limit just considered has the form
$$
 \alpha\,\mu_+\otimes\delta_+ + (1-\alpha)\,\mu_-\otimes\delta_-
 \quad(0\le\alpha\le1). \tag{9}
$$
This classification is for sequences of good boundaries. In particular it allows the existence of other Gibbs states in the same dimension.

## 4. A fixed central average

Write $X_b$ for the spin average on $B_b$ of fixed radius $b$. With brackets for the thermal expectation, (9) gives
$$
 \sup_{\eta\ {\rm good}} |m_N(\eta)-m_*\langle Y_N\rangle|\longrightarrow0,
 \qquad
 \lim_{b\to\infty}\limsup_{N\to\infty}\sup_{\eta\ {\rm good}}
 \langle |X_b-m_*Y_N|\rangle=0. \tag{10}
$$
For the first assertion use compactness and (9) directly. For the second, first apply (9) at fixed $b$, then use convergence of the averages in each pure phase. To see the latter, under $\mu_+$ condition outside $B_r$. The conditional expectation of $\sigma_0$ is bounded above by its finite-box plus expectation $m_r^+\downarrow m_*$. Multiplying by $\mathbf 1_{\{\sigma_z=+\}}$ for $z$ outside gives $\operatorname{Cov}_{\mu_+}(\sigma_0,\sigma_z)\le2(m_r^+-m_*)$. Translation invariance then implies that the variance of $X_b$ tends to zero. Spin reversal gives the other phase.

The [interval argument](intervals.md) will use (8) and (10) together.
