# Formal Resolution of Conjecture 4 of Ladas, Lugo, and Palladino (2012)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5018](https://img.shields.io/badge/unsolved--science-PR%20%235018-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5018) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543073.svg)](https://doi.org/10.5281/zenodo.25543073)

This directory contains a complete, standalone, machine-checked proof in pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) of **Conjecture 4 (p. 314)** from:

> G. Ladas, G. Lugo, and F. J. Palladino, *"Open problems and conjectures on rational systems in three dimensions"*, *Sarajevo Journal of Mathematics*, Vol. 8 (21), No. 2 (2012), pp. 311–321, DOI: `10.5644/SJM.08.2.11`.

## Statement of Conjecture 4

Consider the general second-order rational difference equation with non-negative parameters $\alpha, \beta, \gamma, A, B \ge 0$ and $C > 0$:

$$z_{n+1} = \frac{\alpha + \beta z_n + \gamma z_{n-1}}{A + B z_n + C z_{n-1}}, \qquad n = 0, 1, 2, \dots$$

**Conjecture 4 (Ladas–Lugo–Palladino 2012, p. 314; originally Kulenović–Ladas 2001):**
Assume $C > 0$ and that an equilibrium point $\bar{z} \ge 0$ (with well-defined denominator $A + B\bar{z} + C\bar{z} > 0$) is locally asymptotically stable. Then $\bar{z}$ is a global attractor of all positive solutions of the equation.

In fact, the formalized theorem `Conjecture4.conjecture4_ladas_lugo_palladino_2012` establishes the conclusion under the even weaker topological hypothesis that $\bar{z}$ is locally attractive on positive orbits near $\bar{z}$ (which is strictly implied by local asymptotic stability).

## Files

| File | Description |
| :--- | :--- |
| `Conjecture4.lean` | Complete standalone Lean 4 formalization (`Init`-only, zero external imports, zero custom axioms) |
| `lean-toolchain` | Pinned Lean 4 version (`leanprover/lean4:v4.36.0`) |
| `verify_all.py` | Portable Python 3 stdlib-only audit, numerical check, and Lean 4 compilation/axiom verifier |
| `REPORT.md` | Full mathematical and formalization report, proof architecture, and verification summary |

## Verification

Run the standalone verification script (requires Lean 4 `v4.36.0` on `PATH`, via `LEAN_BIN`, or in `~/.elan`):

```bash
python verify_all.py
```

Or compile the Lean 4 file directly:

```bash
lean Conjecture4.lean
```

The final `#print axioms Conjecture4.conjecture4_ladas_lugo_palladino_2012` command confirms that the proof depends exclusively on standard Lean 4 axioms (`[propext, Classical.choice, Quot.sound]`).

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543073](https://doi.org/10.5281/zenodo.25543073)
- **Concept DOI (all versions):** [10.5281/zenodo.25543072](https://doi.org/10.5281/zenodo.25543072)
- **Zenodo Record:** https://zenodo.org/record/25543073
