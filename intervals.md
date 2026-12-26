# The probability of an interval

We adapt the probabilistic steps of [Kuang's planar proof, §§1, 3–5](https://github.com/fykuang02/open-problem/blob/a7d32fe0aff4f6ea870a573303f600122dcf2b5c/problems/PC-13163/README.md) using the uniform [phase estimates](phases.md). The geometry now enters through (8)–(10). The number $n$ of independent incident signs is of order $N^{d-1}$. Write $m=m_N(\eta)$ and let $\eta^i$ flip sign $i$.

## 1. Sensitivity to the signs

Write $\tau=\tanh(2\beta)$ and let $x_i$ be the interior neighbor of sign $i$. Reweighting the Gibbs law by $\exp(-2\beta\eta_i\sigma_{x_i})$ yields
$$
 b_i(\eta):=|m_N(\eta^i)-m|
 =\frac{\tau\,\operatorname{Cov}(\sigma_0,\sigma_{x_i})}
 {1-\tau\eta_i\langle \sigma_{x_i}\rangle}. \tag{11}
$$
Covariances are thermal. Conditioning a spin to be plus instead of minus gives a larger law by monotone coupling, hence all two-spin covariances are nonnegative.

For adjacent sites $x,y$ and any $z\ne y$,
$$
 \operatorname{Cov}(\sigma_z,\sigma_y)\ge
 u\,\operatorname{Cov}(\sigma_z,\sigma_x) \tag{12}
$$
for a fixed $u\in(0,1)$ depending on $d,\beta$. Couple the two laws conditioned on $\sigma_z=\pm1$ in increasing order. The conditional mean at $y$ is the hyperbolic tangent of $\beta$ times the sum of its neighbors. The minimum increment from changing any one neighbor from minus to plus is some $2u>0$ among the finitely many possible neighbor sums. If the coupled spins at $x$ differ, the two conditional means at $y$ therefore differ by at least $2u$. Averaging proves the bound for the differences of expectations under the two conditionings. These differences equal twice the respective covariances divided by $1-\langle\sigma_z\rangle^2$, proving (12).

**Many responsive signs.** For any compact interval $K\subset(-m_*,m_*)$ there is $\kappa>0$ such that, on every good boundary with $m\in K$, at least $\kappa n$ signs incident to the central plate $U_N$ have $b_i\ge\kappa$ for all large $N$.

Indeed (10) gives a fixed positive lower bound $\delta$ on both probabilities of $Y_N=\pm1$. By (8) the corresponding conditional means of $L_N$ are at least $1/3$ and at most $-1/3$, respectively, for large $N$. Thus $\operatorname{Cov}(Y_N,L_N)\ge4\delta^2/3$. Choose a large fixed $b$ in (10). Since $|L_N|\le1$,
$$
 \operatorname{Cov}(X_b,L_N)
 \ge m_*\operatorname{Cov}(Y_N,L_N)-2\langle |X_b-m_*Y_N|\rangle
 \ge c_K>0.
$$
Apply (12) along paths of length at most $db$ from each site of $B_b$ to the origin, holding a site of $U_N$ fixed as $z$. Average over both sets and use (11). The sum of $b_i$ on this plate is at least a constant times $n$, since $|U_N|/n$ stays bounded below. As $b_i\le2$, this proves the assertion.

Monotonicity and fairness give
$$
 \mathbb E_\eta\sum_{i=1}^n b_i
 =2\mathbb E_\eta\!\left[m_N(\eta)\sum_i\eta_i\right]\le2\sqrt n .
$$
The probability of boundaries outside the good set is exponentially small in $n$. We conclude that
$$
 \mathbb P\{m\in K\}\le C_K/\sqrt n . \tag{13}
$$

## 2. A lower bound in a coarser interval

Fix $I=(t-h,t+h)$ with $h>0$ and closure in $(-m_*,m_*)$. Let $f=\mathbf 1_{\{m\ge t\}}$. Spin reversal and (13) give $\mathbb P\{f=1\}\to1/2$, by applying (13) to a compact interval containing 0 and $t$.

All **good** endpoints of edges of the sign cube across which $f$ changes have $m$ in some fixed compact interval $K\subset(-m_*,m_*)$ for large $N$. Otherwise, by (9) some such endpoint would converge locally along a subsequence to a pure phase. The law at the other endpoint is dominated by $e^{4\beta}$ times the first, by the reweighting in (11). Any joint subsequential pair of local limits inherits that domination. Both limiting laws satisfy the Gibbs equations, also for the possibly exceptional neighbor. A Gibbs law dominated by a constant times $\mu_+$ must equal $\mu_+$. Indeed, after subtracting a sufficiently small positive multiple of that law from $\mu_+$, the normalized remainder is another Gibbs law, and $\mu_+$ dominates both by monotonicity. Equality of their convex combination to $\mu_+$ forces equality on all increasing local functions. Spin reversal gives the same conclusion for $\mu_-$. Thus the two center expectations would converge to the same endpoint, making it impossible to straddle $t$. Enlarge $K$ within the interior to contain $\overline I$ as well.

Here is an elementary vertex-boundary estimate. For a subset of the fair $n$-cube of probability $p$, its outside neighbors have probability at least $p(1-p)/\sqrt n$. The one-dimensional case is immediate. Write the two section probabilities as $p+v,p-v$, $v\ge0$. Crossing between sections gives outside probability at least $v$. Within sections the induction bound gives at least $(p(1-p)-v^2)/\sqrt{n-1}$. If $v<p(1-p)/\sqrt n$ then $v^2\le p(1-p)/(4n)$, and the latter bound suffices since $1-1/(4n)\ge\sqrt{1-1/n}$.

Apply this estimate to $\{f=1\}$ and discard the exceptional boundaries. We obtain
$$
 \mathbb P\{m\in K\}\ge c/\sqrt n . \tag{14}
$$

## 3. Small controlled changes

For a uniform patch of signs on a face, changing its middle sign has arbitrarily small effect on $m$ as the patch size grows, uniformly in the remaining boundary. We use [Fröhlich and Pfister, *Semi-infinite Ising model II*, Lemma 3.5(a)](https://doi.org/10.1007/BF01217679), the uniqueness theorem for the half-space with uniform wall field in the equal-coupling case. Here the bulk and layer couplings and the wall field magnitude are all one, the bulk field is zero, $d\ge2$ and $\beta$ is finite. A negative wall follows by spin reversal.

More explicitly, take a patch of odd side $\ell$ and a half-box just inside it, with that base and depth $\ell$. As $\ell\to\infty$ the gap $g_\ell$ of mean spins just inside the midpoint, for all-plus versus all-minus conditions on the other sides, tends to zero by compactness and half-space uniqueness. Those conditions bound the two expectations there conditioned on $\sigma_0=\pm1$ whenever the center is outside the half-box, by finite-volume comparison. Hence the covariance with $\sigma_0$ is at most $g_\ell/2$. Choose a fixed $\ell$ so that $\tau g_\ell/(2(1-\tau))<h$. By (11) a midpoint flip in such a uniform patch has $b_i<h$.

Partition the exterior positions over $U_N$ into disjoint tiles of large fixed side $M$ along the face, ignoring a remainder of $o(n)$ signs. Choose $M$ so large that, except with probability $Ce^{-cn}$, all but $\kappa n/2$ of these positions lie in tiles containing **both** a uniform positive patch and a uniform negative patch of side $\ell$. Indeed, in a tile the failure probability is at most
$$
 2\left(1-2^{-\ell^{d-1}}\right)^{\lfloor M/\ell\rfloor^{d-1}},
$$
using disjoint subtiles. This can be made arbitrarily small, and failures in distinct tiles are independent, so the claim follows from the binomial tail bound. Here $\kappa$ is from §1 for the fixed $K$.

Combine the failure of this tile property and the bad boundaries into an event $\mathcal E$ of probability at most $Ce^{-cn}$. For $\eta\notin\mathcal E$ with $m\in K\setminus I$, there are at least $\kappa n/2$ responsive positions in successful tiles. When $m<t$, choose the midpoint of a negative patch in each such tile, and when $m>t$ use a positive patch. There are at least $\rho n$ distinct choices with $\rho=\kappa/(2M^{d-1})$. From any responsive position in the tile to the selected midpoint the inner sites are linked by at most $(d-1)M$ steps along the top face, avoiding the origin. By (11)–(12), each chosen flip has
$$
 0<s:=\kappa u^{(d-1)M}\frac{1-\tau}{1+\tau}\le b_i<h .
$$
The flip moves $m$ toward $t$ by monotonicity, stays in $K$ and decreases the distance by at least $s$.

For integers $j\ge0$ put $T_j=\{\eta:m\in K,\ |m-t|<h+js\}$. Every configuration in $(T_{j+1}\setminus T_j)\setminus\mathcal E$ has at least $\rho n$ neighbors in $T_j$. Each target has at most $n$ incoming edges. Counting gives
$$
 \mathbb P(T_{j+1})\le (1+\rho^{-1})\,\mathbb P(T_j)+\mathbb P(\mathcal E).
$$
A fixed number of iterations greater than $2/s$ reaches all configurations with $m\in K$. Together with (14) and the exponentially small exception this gives $\mathbb P\{m\in I\}\ge c_I/\sqrt n$. The constants may depend strongly on the interval. This and (13) prove the probability assertion in the [theorem](README.md).

## 4. One fixed exterior field

The signs used at different radii lie on disjoint shells, so the events for the expectations at successive sizes are independent. Almost surely all sufficiently large boundaries are good by summability. Thus every subsequential limit is a mixture by (9), and its center expectation determines its mixture weight.

For $d=2,3$ the lower bound is not summable. By independence and Borel–Cantelli, almost surely every open interval with rational endpoints and closure inside $(-m_*,m_*)$ is visited infinitely often. Consequently each point of $[-m_*,m_*]$ is approached along a subsequence. Compactness and (9) give the entire segment of Gibbs laws as claimed.

For $d\ge4$ the upper bound is summable. Almost surely every compact subinterval of the interior is eventually avoided, by a countable exhaustion. Only the two endpoints can remain, and both occur almost surely since spin reversal and (13) give limiting probability $1/2$ to each sign of $m$, with independence over the radii. This completes the proof.
