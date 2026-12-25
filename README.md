# Uniqueness of the scaled pair

> **Folded and archived.** This repository has been folded into [HeywoodGeblomi/teichmuller-computational-notes](https://github.com/HeywoodGeblomi/teichmuller-computational-notes), which is now the front door for this work. This repository is archived (read-only) and kept as the record; nothing in it was deleted or changed apart from this note.

This public repository certifies a **uniqueness lemma**, not a measurement of the global Masur–Veech average of \(\lambda_1^+\), \(\lambda_2^+\) on \(H_1^+\) of \(\Omega E_D(6)\). The average stays open. `promote_ready` stays `false`.

If the positive parts are in ratio \(2:1\), and if \(\lambda_1^+ + \lambda_2^+ = 6/7\), then the pair is uniquely \(4/7\) and \(2/7\). The sum \(6/7\) is established in the literature (Eskin–Matheus, arXiv:1210.2157, pp. 13–14, citing Eskin–Kontsevich–Zorich, arXiv:1112.5872; together with Chen–Möller, arXiv:1104.3932, and Möller, arXiv:1111.2624). The \(2:1\) ratio is **not** established: it comes only from a single closed geodesic in a simplified two-torus model, and Eskin–Matheus report the individual exponents as unknown (numerically \(\lambda_1^+ \approx 0.58\), \(\lambda_2^+ \approx 0.26\)).

The lead theorem is `unique_scaled_pair` in [`lean/PeriodicRawSpectrum.lean`](lean/PeriodicRawSpectrum.lean). The four-decimal JSON spellings `0.6667`, `0.3333`, `0.5714`, and `0.2857` are typography for \(2/3\), \(1/3\), \(4/7\), and \(2/7\); they are not those rationals. See [`docs/UNIQUENESS_LEMMA.md`](docs/UNIQUENESS_LEMMA.md) and [`lean/README.md`](lean/README.md).

Cursor cloud-agent run data for this formalization is in [`cursor/`](cursor/).

Where the 2:1 comes from: [`a_to_ratio/`](a_to_ratio/) derives it in Lean from the stored matrices `A` and `M_plus`, not from the stored exponent numbers. That holds only in a simplified two-torus model. With the other sign choice for the twists, the ratio there is about 1.40.

## Run

With [elan](https://github.com/leanprover/elan) so the pinned toolchain `leanprover/lean4:v4.35.0` is installed:

```sh
cd lean && lake build
```

JSON correspondence check (does not write under `data/`):

```sh
python3 scripts/check_raw_lyapunov_correspondence.py
```

No Mathlib and no `sorry`. Core `Rat` only.

## What this does not prove

- The individual Lyapunov exponents \(\lambda_1^+, \lambda_2^+\) on \(H_1^+\) of \(\Omega E_D(6)\) (the \(\rho\)-invariant 4D part, per Eskin–Matheus's sign convention). They remain open; the \(4/7, 2/7\) pair stays unproved.
- That a single closed geodesic's ratio, or the toy-model matrix \(A\) / `M_plus`, determines the locus exponents. [`a_to_ratio/`](a_to_ratio/) checks `2:1` only in the toy model (and gets ~1.40 with the other twist sign).
- Any claim that Yu–Zuo (arXiv:1203.6053) prove individual Lyapunov exponents on \(\mathcal{H}(6)^{\mathrm{even}}\). Their Table 2 gives Weierstrass exponents `4/7, 2/7, 1/7` (filtration degrees), not individual Lyapunov exponents.
- An interval or QR remainder bound.

This is a public snapshot of the uniqueness-lemma work at commit `7b7447be237146a6be1dfac4ccca08a364a1d0a0`. The original measure-average project remains private.
