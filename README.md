# Busch's theorem: Born-rule uniqueness on quantum effects

Kernel-checked Busch (2003), finite dimension: every generalized
probability measure on the effects of a complex matrix algebra —
nonnegative on effects, additive whenever a sum of effects is again an
effect, normalized at the identity — is represented by a **unique**
density matrix via the trace pairing. Existence and uniqueness are both
compared (`busch_representation`). This is Born-rule uniqueness in the
POVM reading, valid in every finite dimension — already at dimension 2,
where Gleason's theorem (which requires dimension at least 3) does not
apply. No continuity is assumed anywhere: the analytic heart — that for a
normalized measure, nonnegativity plus additivity force real
homogeneity on the effect interval — is compared separately
(`homogeneity_automatic`). The
compared statements use only Mathlib vocabulary (`Matrix.PosSemidef`,
`Matrix.trace`) — zero custom definitions. Axioms on both compared
theorems: `propext`, `Classical.choice`, `Quot.sound`.

`Challenge.lean` states the two results with placeholder proofs;
`Solution.lean` proves both by transfer from the `PdtBusch`
development; `comparator.json` is the machine comparison surface;
`formalization.yaml` carries sources, classification, and disclosure.

Build:

```
lake exe cache get
lake build
```

(pinned toolchain and Mathlib; a green build is the kernel
verification).

This entry is part of a larger kernel-verified development:
[stalex444/pdt-lean](https://github.com/stalex444/pdt-lean)
(Zenodo concept DOI
[10.5281/zenodo.21210683](https://doi.org/10.5281/zenodo.21210683)).
