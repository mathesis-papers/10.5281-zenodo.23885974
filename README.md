# Proof of Arkadeep Dutta's edge-collision ratio conjecture (OEIS A396659)

**Authors:** Haobo Ma, Wenlin Zhang

We prove the conjecture in Arkadeep Dutta's OEIS A396659, revision 16, FORMULA, third statement: T(n,n^2)/T(n,n^2+1)=(2n-1)/n for every n>=2. Here T(n,k) counts length-k walks from a fixed vertex of the complete looped directed graph on n labeled vertices, visiting every vertex and repeating an edge for the first time at step k. An omitted-edge classification and marked loop insertion prove the ratio. We also establish the entry's two companion formulas, T(n,n+1)=n! and T(n,n^2+1)=(n!)^n, with the linear-walk normalization explicit.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.23885975](https://doi.org/10.5281/zenodo.23885975)
- Concept DOI: [https://doi.org/10.5281/zenodo.23885974](https://doi.org/10.5281/zenodo.23885974)
- License: CC-BY-4.0
- Version: 4
- Mathesis record: [oeis-a396659-edge-collision-ratio](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a396659-edge-collision-ratio?version=4)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of Arkadeep Dutta's edge-collision ratio conjecture (OEIS A396659). Mathesis, version 4. https://doi.org/10.5281/zenodo.23885975

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d1876cfbbef8c13023311126691b180eefa69569/D5/S3/Combinatorics/Graph/Walks/CollisionPrefix.lean) | No public receipt |
| Lemma (s2) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d1876cfbbef8c13023311126691b180eefa69569/D5/S3/Combinatorics/Graph/Walks/CollisionPrefix.lean) | No public receipt |

## Contributions

Original authors are listed above. Formalization contributors and attribution are retained in `formalization/nodes.json`; repository pull requests do not confer verification or credit. Submit formalization attempts through the Mathesis attempt path described in [CONTRIBUTING.md](CONTRIBUTING.md).
