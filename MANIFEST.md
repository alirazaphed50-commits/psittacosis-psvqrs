# Manifest — what is in this deposit and what is still missing

**Read this before publishing the deposit.** The Code availability statement in the
manuscript promises scripts that regenerate every figure and table. That promise is not
yet met by the contents below.

## Present and tested

| Path | Contents | Reproduces |
|---|---|---|
| `src/psittacosis/params.py` | Table 1 rates, `R_0^p`, endemic equilibrium (eq. 7) | Table 1 |
| `src/psittacosis/model.py` | method-of-steps RK4 integrator, periodic orbit, Floquet multipliers | §4.1 orbit and multipliers |
| `src/psittacosis/psvqrs.py` | data re-uploading circuit, trigonometric interpolation, residual loss, exact gradient, training | §3.2, §4.2 |
| `src/psittacosis/human.py` | human block as a linear filter (Thm 3), Corollary 1 | §4.2 notifications |
| `scripts/01_validate.py` | checks the reconstruction against the published numbers | — |
| `scripts/02_train_solver.py` | trains PS-VQRS, compares with the reference orbit | §4.2, Table 4 |

Verified against the paper: Floquet pair −0.4031 ± 0.2964i (published −0.403 ± 0.297i),
leading reservoir modulus 0.5004 (0.50), echo period 2.51 yr (2.5), real multiplier
0.3679 (0.368), `S_p` range 0.1932–0.2982 (0.19–0.30), 72 trainable parameters (72),
circuit-count ratio 75.9 (76), Theorem 5a residual 8.5e−17, Theorem 5b 1.4e−14.

## MISSING — must be added before the deposit is published

1. **The data extracts.** See `data/README.md` for the expected files and format.
2. **The likelihood and calibration scripts.** Negative binomial likelihood, differential
   evolution + Nelder–Mead, the AIC comparison of the three seasonal variants
   (Table 2), the adaptive Metropolis sampler (eight chains × 4000) and the posterior
   (Figure 3), the rolling-origin test and the 2026 forecast (Figure 2).
3. **The classical spectral-collocation benchmark** used for Figure 6c.
4. **The shot-noise training runs** behind Figure 7c, and the width-versus-depth
   experiments behind Figure 7a and Appendix C.
5. **The figure scripts** for Figures 2, 3, 6, 7 and 8.
6. **The point parameter estimates** `(beta_p, a_p, beta_h, a_h, phi, S_p(0), I_p(0), k)`
   as a machine-readable file. The paper reports posterior medians only; without the
   point values the orbit, the Floquet analysis and the solver results cannot be
   reproduced from the manuscript alone.

## Known inconsistency to resolve first

`c_E` is **33.100** in Table 1 (δ_p = 26.1, μ_p = 0.5, α = 6.5) but **33.112** in the
Appendix C worked example (`G_2 = 0.59691/0.02001 − 33.112 = −3.2815`). The difference,
0.012, equals `μ_h = 1/83`. `params.py` exposes both (`C_E`, `C_E_APPENDIX_C`); the orbit
moves by under 0.01 % and the multipliers not at all, but one of the two numbers is
wrong and a public deposit makes it trivially checkable.

## Provenance of the present code

The modules and scripts listed above were written from the specification in the
manuscript — the equations, Table 1, Section 3.2 and Appendices B–C — and validated
against the published numbers. They are an independent implementation, not the code that
originally produced the published results. If the original calibration and solver code is
deposited instead, replace these files and delete this note; if both are deposited, say
which produced which figure.
