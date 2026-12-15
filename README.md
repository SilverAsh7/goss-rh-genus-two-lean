# Goss's Riemann hypothesis for the full zeta function of curves of genus at most two over 𝔽₂

Companion repository for the preprint **Goss's Riemann hypothesis for the full zeta function of curves of genus at most two over 𝔽₂** (Version 1), Zenodo, DOI [10.5281/zenodo.25217861](https://doi.org/10.5281/zenodo.25217861).

Let $X$ be a smooth projective geometrically connected curve over $\mathbb{F}_2$ of genus at most two, let $\infty$ be a rational point of $X$, and let $A$ be the ring of functions on $X$ regular away from $\infty$. For $n\in\mathbb{Z}_2$ let $Z_n(u)=\sum_I\langle I\rangle^n u^{\deg I}$ be the Goss zeta function of $A$, summed over all nonzero ideals $I$ of $A$. We prove that there is a number $N_X$ such that for every $n\in\mathbb{Z}_2$ all zeros of $Z_n$ except at most $N_X$ of them, counted with multiplicity, are simple, have pairwise distinct absolute values and lie in an explicit finite purely inseparable extension of the completion of $\mathbb{F}_2(X)$ at $\infty$. For ordinary curves this is contained in a theorem of Kramer-Miller and Upton, and the principal-ideal analogue at positive integers over prime fields in every genus is due to Qiu; the new cases are the non-ordinary curves, including those whose ring $A$ has class number greater than one, at every $2$-adic weight. In characteristic two the leading part of the class sum is a section on the Jacobian whose zero divisor is the pullback, by the Lang isogeny $1-F$, of a single translate of the theta divisor; the class roots are trivialized on the cover defined by the dual isogeny $1-V$. In genus at most two the weights whose formal Frobenius orbit meets this divisor are classified: they occur for exactly one marked curve, $y^2+y=x^5+x+1$ with its point at infinity, at the weights $n=-3\cdot 2^r$. At $n=-3$ the leading class sum vanishes identically and the Newton polygon shifts by one index, $v(C_{2+k}(-3))=2^{k+3}-3k-6$ for $k\ge 6$; this refutes a natural subcurvature estimate, and nine exceptional zeros suffice on this curve for every weight. Over every prime field we show that the excess of the Newton ordinates over the genus-zero ordinates is either eventually constant or at least $\tfrac49$ of the preceding genus-zero ordinate.  Version 1 (14 December 2026).

## Contents

| Folder | What | Licence |
|---|---|---|
| `paper/` | the posted LaTeX source and PDF, identical to the Zenodo record | CC BY 4.0 |
| `lean/` | the Lean 4 / Mathlib formalization, added as it compiles | Apache-2.0 |

## Formalization status

Honest status, updated as work lands. "Stated" means the statement compiles with `sorry`; "proved" means kernel-checked on the standard axioms; "audited" means the statement has passed an independent blind read-back and statement audit.

| Results in the paper | Stated in Lean | Proved | Audited |
|---|---|---|---|
| all numbered results | in progress | in progress | not yet |

The paper itself makes no claim of formalization; Version 1 is a preprint and has not been peer reviewed.

## Citation

Cite the paper by its DOI, 10.5281/zenodo.25217861. See `CITATION.cff`.

Copyright (c) 2026 Willamette Lab under Supercompensation.
