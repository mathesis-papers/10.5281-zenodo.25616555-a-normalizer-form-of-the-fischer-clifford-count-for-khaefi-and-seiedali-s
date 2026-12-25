# A normalizer form of the Fischer–Clifford count for Khaefi and Seiedali’s subgroup problem for involutions

**Authors:** Haobo Ma, Wenlin Zhang

We answer the first Problem of Khaefi and Seiedali (arXiv:2611.00893v1, §4, p. 12) by specializing the Fischer–Clifford class count (Fischer, 1991; see Ali, 2001, pp. 48–52) to involutory automorphisms α of finite groups G. The twisted image W = {α(g⁻¹)g ∣ g ∈ G} is a subgroup precisely when N = ⟨W⟩ is abelian and α acts nontrivially on N_G(K)/K for every subgroup K of index two in N. We prove this by counting affine orbits on N/2N. If G has an abelian subgroup A of index two, then W is always a subgroup of G, and W ≤ A exactly when α(A) = A.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25616556](https://doi.org/10.5281/zenodo.25616556)
- Concept DOI: [https://doi.org/10.5281/zenodo.25616555](https://doi.org/10.5281/zenodo.25616555)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [khaefi-seiedali-twisted-image-subgroup-criterion](https://mathesis-omega-research.apps.chrono-ai.fun/papers/khaefi-seiedali-twisted-image-subgroup-criterion?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A normalizer form of the Fischer–Clifford count for Khaefi and Seiedali’s subgroup problem for involutions. Mathesis, version 1. https://doi.org/10.5281/zenodo.25616556

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/af9b3917c1a5c9f050e1ce84c6cb71ee4d8918b8/D5/S3/FiniteGroups/GeneralizedCayley/TwistedImageNormalizerCriterion.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/af9b3917c1a5c9f050e1ce84c6cb71ee4d8918b8/D5/S3/FiniteGroups/GeneralizedCayley/TwistedImageNormalizerCriterion.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
