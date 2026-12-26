# Controlling the open interfaces

Use $B_N$ as in the [theorem](README.md) and write $\partial B_N$ for its **inner** vertex boundary, the sites at maximum norm $N$. Put $A=N^{d-1}$. The number of independent exterior signs incident to the cube is $n=2d(2N+1)^{d-1}$. Each has just one neighbor $x_i$ inside the cube. Constants denoted by $C,c$ can change and are independent of $N$. When choosing $\beta$, all purely geometric constants are independent of it.

## 1. Cuts and energy

For an interior spin configuration, take the set of **disagreeing** edges whose two endpoints belong to $B_N$. Give lattice edges the adjacency of lying on a common elementary square in the cube. Call a connected component of the disagreement set **open** if it contains an edge of the graph induced by $\partial B_N$, and **closed** otherwise. Size means the number of edges. Edges in the same square need not share an endpoint.

Any union $D$ of components is a cut. Its intersection with each elementary square has even size because all disagreeing edges of that square belong to the same component. The elementary squares generate the cycle space of a box. For example, paths can be reduced by commuting coordinate steps across squares and canceling backtracks. Thus there is a bit $b(x)$ at each vertex changing precisely across $D$, unique up to complementation. This argument also applies when components are computed afresh inside a smaller cube.

Put $\psi_i=b(x_i)$ and let $\eta^\psi$ reverse the exterior signs where $\psi_i=1$. If $D$ is a prescribed cut of size $k$, reversing the spins where $b=1$ sends configurations with all edges of $D$ disagreeing injectively into configurations for $\eta^\psi$. Every edge of the cut gains $2\beta$ in log weight, and all other contributions are preserved. Therefore
$$
 \mu_N^\eta\{D\text{ consists of disagreements}\}
 \le \exp\big(-2\beta k+H_\psi(\eta)\big),\qquad
 H_\psi=\log Z_N(\eta^\psi)-\log Z_N(\eta),
 \tag{1}
$$
where $Z_N$ is the partition function. For a union of closed components take $b=0$ on the connected boundary. Then $H_\psi=0$.

The edge adjacency has bounded degree depending only on $d$. There are at most $C_d^k$ connected edge sets of size $k$ containing a given edge, by walking around a spanning tree in at most $2k$ steps. This will also apply to components computed inside smaller cubes.

## 2. Small total area of open components

For any fixed $\varepsilon>0$, if $\beta$ is large enough, there is a set of good boundaries with probability at least $1-C e^{-cA}$ on which
$$
 \mu_N^\eta\{\text{total size of open components}\ge\varepsilon A\}
 \le C e^{-cA}. \tag{2}
$$
We will fix a small $\varepsilon$ depending only on $d$.

For each fixed mask $\psi$, $H_\psi$ has mean zero by fairness and changes by at most $4\beta$ when one exterior sign is changed. The bounded-differences inequality gives
$$
 \mathbb P\{H_\psi>\beta\lambda A\}\le\exp(-c_d\lambda^2 A).
 \tag{3}
$$
Also $|H_\psi-H_{\psi'}|\le2\beta\,\mathrm{dist}_{\rm Ham}(\psi,\psi')$.

A trace of bits on a shell $\partial B_{N-s}$ with at most $\gamma A$ changes across edges in that shell has at most
$$
 2\sum_{j\le\gamma A}\binom{\lceil C_d A\rceil}{j}
$$
possibilities, by connectivity. The exponential rate per $A$ tends to zero with $\gamma$, by the binomial bound. This applies also to any fixed rule taking the trace to an exterior mask.

Choose a fixed $M=M(d)$ with $2n\le MA$. We claim that simultaneously for all cuts $D$ of size $k\ge\varepsilon A$, outside an exceptional disorder set of probability at most $Ce^{-cA}$,
$$
 -2\beta k+H_\psi\le -a\beta k \tag{4}
$$
for some $a>0$ depending only on $d,\varepsilon$. For $k>MA$, change signs one by one to get $H_\psi\le2\beta n\le\beta k$. Assume henceforth $\varepsilon A\le k\le MA$. Let $p_s$ count the edges of $D$ in the graph induced by $\partial B_{N-s}$.

* **Small boundary variation.** Choose $\delta>0$ sufficiently small that (3) and the trace count give $H_\psi\le\beta\varepsilon A$ simultaneously for $p_0\le\delta A$, with the required exception probability. This proves (4) in this case.
* **Large boundary variation.** Suppose $p_0>\delta A$. Fix an integer $R$ sufficiently large, independent of $N$. Since the shells have disjoint edges, some $1\le s\le R$ has $p_s\le MA/R$. On each face use the bit $s$ steps inward along the normal as the projected mask $\psi'_i$, provided all transverse coordinates of $x_i$ have absolute value strictly below $N-R$. Set the remaining bits to zero. This is a fixed map from the inner trace for each $s$. Take $R$ large enough that (3) with $\lambda=\delta$ and the trace count with $\gamma=M/R$ give $H_{\psi'}\le\beta\delta A$ simultaneously for all these masks at all $R$ possible depths, except with probability $Ce^{-cA}$.

For the comparison in the second case, the normal segments used in the projection are pairwise edge-disjoint, and none of their edges lies in the outer shell graph. Each bit mismatch on such a segment uses at least one edge of $D$. The unused strips have $O_d(RN^{d-2})$ exterior signs, including repetitions of interior neighbors at corners. Hence
$$
 \mathrm{dist}_{\rm Ham}(\psi,\psi')\le k-p_0+O_d(RN^{d-2})
 \le k-\tfrac34\delta A
$$
for large $N$. Consequently
$$
 H_\psi\le\beta\delta A+2\beta(k-\tfrac34\delta A)
 =2\beta k-\tfrac12\beta\delta A.
$$
This gives (4), for example with $a=\min(1,\delta/(2M))$. The good boundaries are those satisfying the two simultaneous trace estimates.

To finish, enumerate possible unions of open components of total size $k$. Choose one root edge on the outer shell per component, order the chosen roots by a fixed rule, and encode the sizes by a composition of $k$. The connected-set bound in §1 gives at most $2^{C_d A}C_d^k$ such choices, increasing $C_d$ if needed. Apply (1) and (4) and sum over $k\ge\varepsilon A$. For sufficiently large $\beta$ this proves (2). Paying this entropy cost after obtaining (4) is important because (3) alone need not control all surface shapes.

## 3. A shell estimate

Let $d\ge3$, $j=d-1$. There is a constant $C_\partial$ depending only on $d$ such that a binary labeling of $\partial B_r$ with $p$ edges of change has
$$
 \min(\#0,\#1)\le C_\partial p^{j/(j-1)}. \tag{5}
$$
Here and below translated boxes obey the same estimates.

We give details. On a $j$-dimensional face of side $m=2r+1$ let $v$ be the size of the minority label. If $v>0$, some coordinate projection of this set has at least $v^{1-1/j}$ sites by the discrete Loomis–Whitney inequality. To recall its short proof, take a uniform point in any finite nonempty set. Sum the entropies of its coordinate deletions, using the chain rule in the same coordinate order. Each conditional entropy of the full point appears $j-1$ times with possibly fewer conditioning variables, so the sum is at least $(j-1)$ times the log of the set size. Each projection entropy is at most the log of the corresponding projection size.

At most $v/m$ of the projected lines are entirely minority. Every other line meeting the minority has an edge of change. Thus
$$
 p\ge v^{1-1/j}-v/m\ge (1-2^{-1/j})v^{1-1/j}.
$$
If $p\le c_0 m^{j-1}$ with $c_0$ small, the majority on each face is strict. On any side of that face at most $p+v/m$ sites differ from the face majority, by considering lines perpendicular to the side. This is less than $m^{j-1}/2$ for small $c_0$. Neighboring faces must then have the same majority. Summing the face bounds proves (5). For larger $p$ use the total shell size at most $2d m^j$.

## 4. Excluding thin interfaces reaching the center

For a suitable $\varepsilon>0$ in (2), on the same good boundaries and at sufficiently large $\beta$,
$$
 \mu_N^\eta\{\text{an open component has an edge inside }B_{\lfloor N/2\rfloor}\}
 \le C e^{-cN}. \tag{6}
$$
In $d=2$ a connected component from that cube to the boundary already has size at least $N/2-O(1)$, which gives (6) by (2). In larger dimension a long thin component could have much smaller size than $A$, so an additional argument is needed.

Anchor at such an edge $e$ and center cubes of radii $r$ at one endpoint. Let $D_r$ be the component of $e$ in the disagreements **restricted to the cube of radius $r$**, with adjacency using squares inside that cube. Write $k_r=|D_r|$ and let $p_r$ count the edges of $D_r$ in its boundary shell. These components are nested. For $r$ from $\lceil N/8\rceil$ to $\lfloor N/4\rfloor$, $k_r\ge r$. To see this, follow a chain of adjacent edges from $e$ to the outer boundary until it first leaves the smaller cube. Any two distinct edges of the chain in the smaller cube that share a square have their whole common square in that cube. The preceding edge is on the smaller shell, since the crossing square has two vertices on each of two consecutive levels in the exiting coordinate. Successive adjacent edges change maximum distance by at most one. Also $p_r\le k_r-k_{r-1}$.

By §1, $D_r$ itself is a cut of the smaller cube. Choose its integrated bit to be 1 on the smaller part of the shell. Reverse spins of bit 1 in the cube only. This repairs $k_r$ disagreements, leaves all other internal edges unchanged, and can affect at most $2d C_\partial p_r^{j/(j-1)}$ edges leaving the cube, by (5). The cube lies strictly inside $B_N$. If
$$
 k_r>4d C_\partial p_r^{j/(j-1)}, \tag{7}
$$
the injection for a fixed $D_r$ gains at least $\beta k_r$ in log weight, with the original exterior signs unchanged. Thus the probability of such a component is bounded, after summing over anchors, radii and connected shapes, by
$$
 C N^{d+1}\sum_{k\ge N/8} C_d^k e^{-\beta k}\le C e^{-cN}
$$
at large $\beta$. The use of a single connected component of the restricted graph is what permits the rooted shape count.

Otherwise, for every radius in this range,
$$
 k_r^{1/j}-k_{r-1}^{1/j}
 \ge \frac{k_r-k_{r-1}}{j k_r^{1-1/j}}
 \ge \frac{p_r}{j k_r^{1-1/j}}\ge c_d>0.
$$
Summing shows $k_{\lfloor N/4\rfloor}\ge c'_d N^{d-1}$. The whole restricted component belongs to the original open component. Choose $\varepsilon<c'_d$ and apply (2) to finish (6).

In [the phase argument](phases.md) we may decrease $\varepsilon$ further by a fixed factor before choosing $\beta$.
