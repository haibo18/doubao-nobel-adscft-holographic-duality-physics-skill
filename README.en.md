# AdS/CFT Holographic Correspondence and Gauge–Gravity Duality

> - **Date:** 2026-12-11 18:20 (Asia/Shanghai)
> - **Field:** Physics (Nobel Physics Prize track)
> - **Status:** Open conjecture — formal statement only, NOT proved.

> **Honesty boundary:** "Candidate" reflects a public-heat/influence topic judgment, not a prize prediction and not original research. The cloud has no Lean toolchain or Mathlib cache; `sorry` in `Topic.lean` is an open goal, not a completed proof.

## 1. Background

The **AdS/CFT correspondence** (holographic duality, gauge–gravity duality) states that a quantum gravity / string theory living in an anti-de Sitter (AdS) bulk spacetime is mathematically equivalent to a conformal field theory (CFT) defined on the lower-dimensional boundary of that bulk. It was conjectured by **Juan Maldacena** in late 1997 (published 1998) in *The Large N Limit of Superconformal Field Theories and Supergravity* (Adv. Theor. Math. Phys. 2:231–252; arXiv:hep-th/9711200), and rapidly given a precise dictionary by Gubser–Klebanov–Polyakov (Phys. Lett. B 428:105, 1998; arXiv:hep-th/9802109) and by Witten (*Anti De Sitter Space And Holography*, Adv. Theor. Math. Phys. 2:253, 1998; arXiv:hep-th/9802150). The standard example pairs 4D N=4 supersymmetric Yang–Mills (a boundary CFT) with type IIB supergravity / string theory on AdS₅ × S⁵.

The idea grew from the **holographic principle** proposed by Gerard 't Hooft (1993, arXiv:gr-qc/9310026) and formulated as a quantum principle by Leonard Susskind (*The World as a Hologram*, J. Math. Phys. 36:6377, 1995; arXiv:hep-th/9409089): the information contained in a volume of space can be encoded on its boundary, with an entropy bound set by the area rather than the volume (Bekenstein–Hawking black-hole entropy).

**Key researchers:** Juan Maldacena (b. 1968-09-10, Buenos Aires; Carl P. Feinberg Professor, Institute for Advanced Study, Princeton); collaborators and developers S. Gubser, I. Klebanov, A. Polyakov, E. Witten, L. Susskind; review by Aharony–Gubser–Maldacena–Ooguri–Oz (Phys. Rept. 323:183–386, 2000; arXiv:hep-th/9905111).

**Recognition (not a Nobel):** Maldacena received the 2008 ICTP Dirac Medal (with Polchinski and Vafa), the 2012 Milner/Breakthrough Prize in Fundamental Physics, the 2012 Pomeranchuk Prize, 2018 Lorentz Medal and Albert Einstein Medal; elected to the US National Academy of Sciences (2013). The 2023 ICTP Dirac Medal was awarded to Harvey, Klebanov, Shenker and Susskind for duality, black holes and holography. To date, AdS/CFT itself has **not** been awarded the Nobel Prize in Physics.

## 2. Open Problem

- Rigorous, non-perturbative proof of the equivalence for the canonical N=4 SYM ↔ AdS₅ × S⁵ example, beyond the large-N / strong-coupling supergravity regime tested so far.
- A precise and complete bulk–boundary dictionary for arbitrary operators, operators of finite N, and finite-temperature / black-hole backgrounds.
- Extension of holography from AdS (negative cosmological constant) to realistic de Sitter cosmology and to a fully non-perturbative quantum gravity that resolves the black-hole information paradox.
- Mathematical status: a widely tested conjecture, not a proven theorem; the `Topic.lean` stub records the open goal with `sorry`.

## 3. Expected Contribution

- A worked non-perturbative definition of quantum gravity through a better-defined boundary QFT, advancing the search for a theory of quantum gravity.
- A calculational bridge: strongly coupled, hard-to-analyze gauge theories (e.g. quark–gluon plasma, heavy-ion collisions) can be studied via weakly coupled classical gravity in the dual bulk (holographic QCD / holographic superconductors / non-Fermi liquids).
- Conceptual resolution of black-hole thermodynamics and the information paradox; spacetime and gravity may emerge from boundary entanglement.

## 4. Limitations and Risks

- Purely theoretical; no direct laboratory experiment confirms the duality, and the de Sitter / realistic-cosmology extension remains speculative.
- The proof works cleanly only in the large-N, strong-coupling limit; finite-N and corrections are hard to control.
- Prize risk: theoretical unconfirmed frameworks are only intermittently recognized by the Physics Committee; 't Hooft's 1999 Nobel was for quantum-electrodynamics gauge theory, not AdS/CFT.
- The Lean stub is not compiled here; no claim of formal proof is made.

## 5. Application Context

- Strong-coupling QCD / quark–gluon plasma transport coefficients (shear viscosity) via dual black branes.
- Holographic models of condensed matter: high-Tc-like non-Fermi liquids, holographic superconductors and strange metals.
- Black-hole information paradox, quantum entanglement and the emergence of spacetime ("it from qubit").

## 6. References

1. J. Maldacena, *The Large N Limit of Superconformal Field Theories and Supergravity*, Adv. Theor. Math. Phys. 2:231–252 (1998); Int. J. Theor. Phys. 38:1113–1133 (1999); arXiv:hep-th/9711200. https://arxiv.org/abs/hep-th/9711200
2. S. Gubser, I. Klebanov, A. Polyakov, *Gauge Theory Correlators from Non-Critical String Theory*, Phys. Lett. B 428:105–114 (1998); arXiv:hep-th/9802109. https://arxiv.org/abs/hep-th/9802109
3. E. Witten, *Anti De Sitter Space And Holography*, Adv. Theor. Math. Phys. 2:253–291 (1998); arXiv:hep-th/9802150. https://arxiv.org/abs/hep-th/9802150
4. Aharony, Gubser, Maldacena, Ooguri, Oz, *Large N Field Theories, String Theory and Gravity*, Phys. Rept. 323:183–386 (2000); arXiv:hep-th/9905111. https://arxiv.org/abs/hep-th/9905111
5. G. 't Hooft, *Dimensional Reduction in Quantum Gravity* (1993); arXiv:gr-qc/9310026. https://arxiv.org/abs/gr-qc/9310026
6. L. Susskind, *The World as a Hologram*, J. Math. Phys. 36:6377 (1995); arXiv:hep-th/9409089. https://arxiv.org/abs/hep-th/9409089
7. Institute for Advanced Study, Juan Maldacena scholar page (honors, CV). https://www.ias.edu/scholars/maldacena
8. ICTP Dirac Medal — 2008 (Maldacena, Polchinski, Vafa) and 2023 (Harvey, Klebanov, Shenker, Susskind). https://www.ictp.it/prize/dirac-medal

## 7. Repository Structure

- `README.md` — Chinese abstract (this file's counterpart).
- `README.en.md` — English abstract (this file), section-aligned with the Chinese one.
- `Topic.lean` — Lean 4 open-problem stub (`namespace NobelDaily`; `sorry` open goal).
- `lakefile.toml` — Lake config; `lean_lib` named `NobelDaily`.
- `lean-toolchain` — `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore` — ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`.
- `CHANGELOG.md` — 0.1.0 initial entry (bilingual).

## 8. License

Apache-2.0. This repository is a research survey / formalization stub, not original research, and makes no prize prediction.
