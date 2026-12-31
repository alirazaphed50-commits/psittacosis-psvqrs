# Psittacosis in Sweden: delayed two-host spillover model and a periodic spectral variational quantum solver

Code and data accompanying:

> A. Raza, U. Shafique, D. Baleanu, O. Babasola, K. Oshinubi and S. Almutairi,
> *A Periodic Spectral Variational Quantum Solver for the Seasonal Orbit of a Delayed
> Bird-to-Human Spillover Model Applied to Psittacosis in Sweden, 2017–2026*.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

> **Before publishing this deposit, read `MANIFEST.md`.** It lists what is present and
> what still has to be added for the Code availability statement in the paper to be true.

## What this is

A delayed two-host model of psittacosis — an avian reservoir, humans as a dead-end host,
seasonal transmission on both routes — calibrated to Swedish monthly notifications, and a
solver that computes its asymptotic seasonal orbit directly rather than by integrating
through a transient.

The solver encodes the phase of the year in a data re-uploading circuit, so every trial
function is a trigonometric polynomial: exactly periodic, with the delay reduced to a
phase shift, and the whole function determined by `2K+1` circuit evaluations. No history
is stored and periodicity is never imposed as a constraint.

No quantum hardware and no quantum SDK are needed. The three-qubit circuit is simulated
exactly on the statevector — an 8-dimensional complex array, batched over the 25 phases.

## Install and run

```bash
pip install -r requirements.txt
export PYTHONPATH=src
python scripts/01_validate.py        # model, orbit, Floquet multipliers   (~20 s)
python scripts/02_train_solver.py    # PS-VQRS training                    (~60 s)
```

Pure NumPy and SciPy. Tested on Python 3.11.

## Layout

```
src/psittacosis/   model, integrator, orbit, Floquet, solver, human block
scripts/           validation and training entry points
data/              notification extracts        (see data/README.md)
results/           generated figures and tables (see results/README.md)
MANIFEST.md        what is here, what is missing, known inconsistencies
```

## Reproducing the published numbers

`scripts/01_validate.py` prints each quantity next to the value in the paper:

| Quantity | Paper | This code |
|---|---|---|
| leading reservoir Floquet pair | −0.403 ± 0.297i | −0.4031 ± 0.2964i |
| modulus / echo period | 0.50 / 2.5 yr | 0.5004 / 2.51 yr |
| real multiplier `e^{−(μ_p+γ)}` | 0.368 | 0.3679 |
| `S_p` range over the year | 0.19–0.30 | 0.1932–0.2982 |
| trainable parameters | 72 | 72 |
| circuit-count ratio | 76 | 75.9 |
| spectral exactness (Thm 5a) | exact | 8.5e−17 |
| trigonometric interpolation (Thm 5b) | exact | 1.4e−14 |
| loss `L` | 2.1e−04 | 1.6–1.7e−04 |
| max orbit error | 4.8e−04 | 2.9–4.8e−04 |

The last two rows vary between runs, because training is sensitive to initialisation:
within a single invocation the three restarts gave losses spanning 1.2e−03, 1.6e−04 and
3.7e−02, and successive invocations have landed anywhere between 2.9e−04 and 4.8e−04 for
the orbit error. The published 4.8e−04 sits inside that range. Treat the two figures as a
band, not a target, and do not read a single better-than-published run as an improvement.

## Note on the parameter values

The manuscript reports posterior medians, not the point estimates behind the orbit, the
Floquet analysis and the solver. `scripts/01_validate.py` therefore recovers
`(beta_p, a_p, phi)` by fitting them to the Appendix C worked example, which gives

```
beta_p = 35.4477   a_p = 0.7252   phi = -0.09479   (peak day 330)   R_0^p = 4.218
```

These reproduce the published orbit and multipliers, but they are a reconstruction. If
the original point estimates are deposited (see `MANIFEST.md`, item 6), use those and
delete this section.

## Data

Official statistics of the Public Health Agency of Sweden. Provenance, access dates and
the two caveats affecting the 2026 comparison are in `data/README.md`.

## Licence

MIT for the code (`LICENSE`). The notification data are the agency's; see
`data/README.md`.

## Citation

`CITATION.cff` carries the machine-readable record. Please cite both the paper and this
deposit.
