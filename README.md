# The Mock Ending Completed

*An orchestration of the Decorated Shadow Obstruction Theorem*

John Zachary Fitch (zack@internetuniverse.org) · ORCID [0009-0007-7953-1531](https://orcid.org/0009-0007-7953-1531)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25740921.svg)](https://doi.org/10.5281/zenodo.25740921)

**DOI:** [10.5281/zenodo.25740921](https://doi.org/10.5281/zenodo.25740921) (all versions; resolves to the latest). Release `v1.0.0` is archived as [10.5281/zenodo.25740922](https://doi.org/10.5281/zenodo.25740922).

The paper is [`mock-ending-completed.pdf`](mock-ending-completed.pdf), 37 pages. This repository also has the LaTeX source.

## Abstract

A <em>mock</em> object is a holomorphic function that is not invariant under its natural symmetry, and that can be repaired by adding the right non-holomorphic companion. The best known example is the Eisenstein series E<sub>2</sub>: it is not a modular form of weight 2, but E<sub>2</sub>(τ) − 3/(π Im τ) transforms like one. This paper is about the companion. The symmetries form a group G, and the functions that we may add form a space, the <em>coefficient module</em>. The failure of a function to be invariant gives a class in the first cohomology group of G with values in this module. A completion exists exactly when this class vanishes. Then there can be several, and any two of them differ by an invariant function in the module.

For each step the paper says whether it is formal, an analytic theorem taken from the literature, or conditional. It closes with what the first example already shows: completion is relative to the chosen coefficient module, and a class that does not vanish in one module may vanish in a larger one.

## Files

| Path | What it is |
|---|---|
| `mock-ending-completed.pdf` | the paper |
| `mock-ending-completed.tex` | its LaTeX source |

## Lean proofs

Results of this paper are proved in Lean 4 with Mathlib, in [`lean/MockEnding`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/MockEnding) of the repository [`lean-proofs`](https://github.com/johnzfitch/lean-proofs). The `README.md` there says which statements are proved, where the formal statement differs from the paper, and what is not formalized.

## The source

The LaTeX source uses Etch & Sketch, my own LaTeX style, which is not public. So the PDF in this repository is the reference copy, and the source is here to be read.

## Use of AI

The paper says in its text what language models did in this work.

## License

The paper and its figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
