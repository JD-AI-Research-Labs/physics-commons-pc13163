# Research notes for PC-13163

## Question and previous work

The [catalogue](https://openrsi.foundation/openrsi-physics/#commons/p/PC-13163) asks about local limits along all integer radii, with the same independent fair field used for every box. The verification mode is expert review. There is no official checking program.

The original reference [van Enter, Netočný and Schaap](https://arxiv.org/abs/math-ph/0408024) treats low-temperature random planar boundaries, including a sparse-sequence result. The discussion [after (2.8) in *On Long Range Ising Models with Random Boundary Conditions*](https://arxiv.org/pdf/2405.08374#page=8) records the conjectured dimension dependence for nearest-neighbor cubes. A search by task number and random-boundary terms found [Feng-Yuan Kuang's planar result, issue 8769](https://github.com/OpenRSI-Foundation/physics-commons/issues/8769). The existing square-root estimate in that submission concerns dimension two. In dimension three, an area bound alone allows a thin interface across the box, and arbitrary Gibbs states need not be mixtures of the constant-boundary phases. These are the two issues addressed here.

## Development, 26 December 2026

1. Considered threshold crossings on the fair sign cube, together with small changes near uniform wall patches. On finding [the planar manuscript](https://github.com/fykuang02/open-problem/blob/a7d32fe0aff4f6ea870a573303f600122dcf2b5c/problems/PC-13163/README.md), adopted its strategy for transferring a coarse crossing probability to a specified interval. Checked the higher-dimensional wall input in [Fröhlich and Pfister, Lemma 3.5(a), p. 67](https://doi.org/10.1007/BF01217679).
2. A union bound over all boundary traces loses too much entropy. Splitting at a threshold for the number of changes on the shell resolves this. With many changes, project onto a shell of lower variation, and charge the Hamming error only to edges outside the original shell graph. This leaves an energy saving proportional to boundary area.
3. To exclude narrow penetrations, use the connected part of the cut seen from an interior anchor in successively larger cubes. A small boundary trace permits an energy-improving local replacement. If no such replacement is available, a shell inequality forces growth of order radius to the power $d-1$. The argument extends from cubic surfaces to every fixed dimension by projection onto coordinate hyperplanes.
4. Instead of assuming a classification of all Gibbs states, retain a macroscopic sign in the local limit. It is stable under every finite resampling. A minority path at the center must stay inside one closed cut, so the limiting phase has no infinite cluster of the opposite spin. An exploration from the boundary identifies the phase.
5. The final interval argument uses thermal covariances, a direct induction for vertex boundaries of the sign cube, and counting of sign flips inside tiles. Summing the probability estimates for the actual disjoint shells gives the almost-sure conclusions.

## Checks and scope

The claim is for fixed finite inverse temperature sufficiently large depending on dimension. Constants in the probability bounds may depend on the fixed interval. No uniform assertion for shrinking intervals, rate of wetting, or classification under arbitrary exterior signs is used.

An independent reading checked the trace projection, local surface replacement, conditional Gibbs equations, phase identification, and the interval proof including the half-space input. After clarifying the local connectivity step, the final review traced all three proof files from the original question through the estimates to the full sequence of sizes. In particular the discarded face strips cost $O(RN^{d-2})$ with $R$ fixed, only the restricted connected piece is counted in the local energy comparison, the sign-conditioning argument precedes the use of pure phases, and only the exterior signs determine the event in each shell. The final pass found no outstanding error. This records internal checks, without implying an independent published review.

Final editorial check, 26 December 2026. Corrected the display delimiters on the finite-volume weights and reviewed the complete argument again, including the projection at corners, relative isoperimetry on the shell, multiple closed components, extremality of the plus and minus phases, wall geometry and sign-cube induction. No further finding.
