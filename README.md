# Negative Resolution of Abate's Open Problem (OP15) on Topological Conjugacy of Parabolic Germs (`arXiv:1107.4876v1`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4739](https://img.shields.io/badge/unsolved--science-PR%20%234739-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4739)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990772.svg)](https://doi.org/10.5281/zenodo.24990772)
[![Verify Lean 4](https://github.com/sntntHb/abate-op15-counterexample-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/abate-op15-counterexample-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) negative resolution of **Open Problem (OP15)** (Section 2.5, lines 1114–1121) of Marco Abate, *Open problems in local discrete holomorphic dynamics* (`arXiv:1107.4876v1`, `ARXM-30050`).

## Main Result

Open Problem (OP15) asks whether every germ $f(z) = z + P_\nu(z) + O(\lVert z \rVert^{\nu+1}) \in \mathrm{End}(\mathbb{C}^n, O)$ whose characteristic directions are all non-degenerate is topologically locally conjugated to the time-1 map $g = \exp(P_\nu)$.

**Theorem (Answer: NO in every complex dimension $n \ge 2$ and every odd $\nu = 2d - 1 \ge 3$):**
On $\mathbb{C}^2$ ($\nu = 3$), let $P_3(z, w) = (-w^3, z^3)$, $Q_5(z, w) = (z(z^4 + w^4), w(z^4 + w^4))$, $X = P_3 + Q_5$, $g = \exp(P_3)$, and $f = \exp(X)$ on $U = \{\lvert z \rvert < 1/4, \lvert w \rvert < 1/4\}$. Then:
- $P_3$ has 4 distinct, Fuchsian, non-degenerate characteristic directions, with $P_3^{-1}(O) = \{O\}$.
- On $\mathbb{R}^2 \subset \mathbb{C}^2$, $P_3$ is Hamiltonian ($x^4 + y^4 = r^4$, exact period $T_0 / r^2$), so $g = \exp(P_3)$ has non-trivial periodic orbits staying inside every open neighborhood of $O$.
- Along $X$, $u(t) = z(t)^4 + w(t)^4$ satisfies $u'(t) = 4 u(t)^2$, forcing $u \equiv 0$, $w \equiv \zeta z$, and $v'(t) = (-2\zeta^3) v(t)^2$ for $v = z^2$, so $f = \exp(X)$ has **no** non-trivial periodic orbits in $U$.
- Therefore $f$ and $g = \exp(P_3)$ are **not** topologically locally conjugated.

*Scope note:* Completely disjoint from Open Problems OP6, OP7, and OP9 (open PRs `#2380`, `#2879`, `#3251`).

## Files

- [`OP15Counterexample.lean`](OP15Counterexample.lean) — 786-line standalone pure Lean 4 (`Init`-only) formalization (11 exported theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only exact algebraic, Simpson quadrature, RK4 dynamical, and Lean hygiene verifier.
- [`REPORT.md`](REPORT.md) — complete proof and verification summary.

## Verification

```bash
lean OP15Counterexample.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
