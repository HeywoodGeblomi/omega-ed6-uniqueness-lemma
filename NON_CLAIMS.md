# Non-Claims

1. We do not claim a proof of the individual Lyapunov exponents $\lambda_1^+, \lambda_2^+$ on $H_1^+$ of $\Omega E_D(6)$. Their exact values remain open (Eskin–Matheus, arXiv:1210.2157, pp. 13–14, report numerical experiments $\lambda_1^+ \approx 0.58$, $\lambda_2^+ \approx 0.26$).
2. The sum $\lambda_1^+ + \lambda_2^+ = 6/7$ holds on every invariant probability measure on $\Omega E_D(6)$ (which is a finite union of Teichmüller curves; McMullen, *Duke Math. J.* 133, Thm 3.4; Lanneau–Nguyen, arXiv:1802.04879, Thm 1.1). Specifically, $L(6)^{\mathrm{even}} = 14/7$ is non-varying (Chen–Möller, arXiv:1104.3932, Thm 1.2, §6.1), $H^-$ contributes $\pm 1/7$ (Möller, arXiv:1111.2624, Prop. 5.1; Eskin–Matheus, p. 13), and Eskin–Matheus (pp. 13–14) cite Eskin–Kontsevich–Zorich (arXiv:1112.5872, Thm 1, eq. 2.1) to conclude $\lambda_1^+ + \lambda_2^+ = 6/7$.
3. Yu–Zuo (arXiv:1203.6053) do **not** prove individual Lyapunov exponents on $\mathcal{H}(6)^{\mathrm{even}}$. Their Table 2 lists `4/7, 2/7, 1/7` as Weierstrass exponents (filtration degrees); Remarks 3.8 and 5.2 equate only their sum to the Lyapunov sum, and Theorem 3.9's line-bundle splitting is for the odd component, not the even one.
4. Containment of $\Omega E_D(6)$ in $\mathcal{H}(6)^{\mathrm{even}}$ is due to Möller (arXiv:1111.2624, Prop. 2.2).
5. The 8-square flatsurf table is a consistency check, not a Prym-filtered spectrum.
6. `promote_ready = false`.

The Lean uniqueness lemma (`unique_scaled_pair`; see [docs/UNIQUENESS_LEMMA.md](docs/UNIQUENESS_LEMMA.md)) certifies only that assuming a $2:1$ positive ratio together with $\lambda_1^+ + \lambda_2^+ = 6/7$ forces $4/7$ and $2/7$. The $2:1$ ratio is not established by the literature and comes here only from a simplified two-torus toy model.
