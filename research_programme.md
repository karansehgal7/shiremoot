# The Shiremoot research programme

**Document class:** Programme-level research roadmap.
**Author:** Karan Sehgal, Canterbury, Kent, United Kingdom.
**Date of this revision:** 9 December 2026.
**Companion document:** [`README.md`](README.md).

---

## Preface

This document sets out the structure of the Shiremoot research programme as a whole, across all planned sub-products. Each sub-product is an independent research contribution, developed in its own repository, with its own methods paper. The programme-level view here coordinates their sequencing, their shared compliance baseline, their dependency relationships, and their collective publication strategy.

Programme-level decisions recorded here are binding on every sub-product repository; sub-product-level decisions are recorded in each sub-product's own scope and roadmap documents.

---

## Horizon 1 — Completed research

### Shiremoot Finance (reference implementation)

The first implementation artefact of the programme. Scope: Pillar A of the four-pillar architecture — a shielded Q-MDP controller that enforces the four PRA SS1/23 principles as runtime invariants rather than post-hoc governance overlays.

**Repository:** [`karansehgal7/shiremoot-finance`](https://github.com/karansehgal7/shiremoot-finance).
**Reference release:** `v1.0.0-slice10` (commit SHA `96336e5`).
**Methods paper:** *A Shielded Q-MDP Controller with Verifiable Audit Invariants for Partially Observable Decision Systems under PRA SS1/23* (Sehgal, 2026). arXiv preprint dispatched 9 December 2026; identifier pending moderation announcement.

**Deliverables shipped:**

- Executable reference implementation of the four-layer shielded gate, the belief estimator, the tier-aware regulatory conformal gate, the tamper-evident audit architecture, and the empirical evaluation machinery.
- Thirty-five-assertion falsifiable hypothesis test suite encoding six hypotheses (H1, H1′, H3, H4, H5, H6).
- Empirical evaluation on two public bankruptcy benchmarks (Taiwanese BUSN9860; Polish Companies Bankruptcy, UCI #365).
- Hugging Face-format model card describing the controller as a research artefact.

**Research question answered:** The four PRA SS1/23 principles are implementable as checked runtime invariants, and the controller cannot take an uncompliant commit action when they are expressed that way.

**Headline empirical finding:** *the shield fires where it should*. Under severe class imbalance and the SS1/23-mandated conservative operating threshold, the controller refuses to commit on regimes that neither champion nor challenger can defend on a bootstrap confidence interval; verdict distribution tracks operating difficulty across jurisdictions.

---

## Horizon 2 — Research in flight

### arXiv v1 preprint (dispatched 9 December 2026)

The methods paper is under arXiv moderation. On announcement it will be the primary citation anchor for the Shiremoot Finance reference implementation and, by extension, the foundational citation for the programme as a whole. A v2 revision was dispatched immediately after v1 to replace the Pillar A architecture figure with a clean conceptual diagram.

### IEEE IJCNN 2027

The methods paper is prepared for submission to IEEE IJCNN 2027. Submission window expected in January to February 2027 for the July 2027 conference. Trust, safety, and governance track targeted on the strength of the paper's PRA SS1/23 anchoring, bootstrap-CI verdict comparator, and falsifiable hypothesis verification protocol.

### Workshop variants for 2027 cycles

Compressed workshop versions of the methods paper are maintained in the Shiremoot Finance repository under `docs/papers/shielded_qmdp_workshop.tex` for opportunities including ICLR, AAAI, and IASEAI 2027 workshop calls expected January to March 2027.

### IEEE TNNLS and IEEE TAI journal extensions

Planned follow-ups once the Shiremoot Regulatory sub-product lands and provides the cross-jurisdictional regulatory corpus retrieval machinery needed for the systems-paper framing. The TNNLS extension emphasises the mathematical foundations of the four-layer gate; the TAI extension emphasises cross-jurisdictional systems integration.

---

## Horizon 3 — Planned research programme

### Immediate next sub-product — Shiremoot Regulatory

**Repository:** `karansehgal7/shiremoot-regulatory` (to be stood up).
**Scope:** Memory-as-a-Model distillation and deduplicated retrieval augmented generation with Group Relative Policy Optimisation over the Prudential Regulation Authority, Financial Conduct Authority, European Banking Authority, and Bank of England regulatory corpora.
**Research questions:**
- *Q3.* Under what retrieval-citation-faithfulness guarantees can a retrieval-augmented language model system be operated inside a PRA-regulated model inventory?
- *Q4.* Does a Group Relative Policy Optimisation objective improve auditability compared with supervised fine-tuning on the same corpus?
**Regulatory anchors:** PRA FS2/24; FCA AI principles; PRA DP5/22.
**Methodological anchor:** MeMo (Memory-as-a-Model), arXiv:2605.15156.
**Target venue:** NeurIPS 2027 Safe ML workshop or equivalent, conditional on calls for papers.

### Full forward sequence

| Order | Sub-product | Dependencies |
|---|---|---|
| ✅ | Shiremoot Finance | None |
| ⚡ Next | Shiremoot Regulatory | Shared compliance baseline only |
| ⬜ | Shiremoot Fairness | Shared primitives (via shiremoot-core) |
| ⬜ | Shiremoot Stress | Shiremoot Fairness challenger baseline |
| ⬜ | Shiremoot Cyber | Shiremoot Regulatory GRPO pipeline; `shiremoot-core` extraction trigger |
| ⬜ | Shiremoot Treasury | Shiremoot Finance audit snapshot architecture |
| ⬜ | Shiremoot Forecasting | `shiremoot-core` shared regime-splitter and drift-detector |
| ⬜ | Shiremoot Advisory | At least two shipped sub-products |

### Parallel programme — Shiremoot Climate

A separate research lane operates under the shared Shiremoot parent brand against PRA SS3/19 (climate financial risk) and the ISSB / CSRD / TCFD disclosure frameworks. Two initial sub-products are planned: Shiremoot Climate Core and Shiremoot Climate Scope3. The Climate lane opens after Shiremoot Regulatory ships, in order to protect single-author programme bandwidth.

### Shared foundation — `shiremoot-core` extraction

**Repository (planned):** `karansehgal7/shiremoot-core`.
**Scope:** The shared primitives consumed by three or more sub-products — audit snapshot architecture, four-layer gate protocol, drift detector interfaces, regime splitter abstractions, bootstrap comparator, empirical runner skeleton.
**Decision point:** Extraction is deferred until the code-reuse pattern across sub-products stabilises; anchored to the Shiremoot Cyber sub-product as the expected trigger point. The anti-pattern to be avoided is premature abstraction; the invariant that forces the extraction is the appearance of the third copy of a shared primitive across independent sub-products.

---

## Dependency graph

```
Shiremoot Finance (shipped)
    │
    ├──► Shiremoot Regulatory (independent — shared compliance baseline only)
    │        │
    │        └──► Shiremoot Cyber (depends on Regulatory GRPO pipeline)
    │                 │
    │                 └──► shiremoot-core extraction trigger
    │                           │
    │                           ├──► Shiremoot Forecasting (depends on shared regime/drift)
    │                           └──► Shiremoot Fairness (depends on shared primitives)
    │                                    │
    │                                    └──► Shiremoot Stress (depends on Fairness challenger baseline)
    │
    └──► Shiremoot Treasury (depends on Shiremoot Finance audit snapshot architecture)

Shiremoot Advisory (depends on at least two shipped sub-products)

Shiremoot Climate Core ─── Shiremoot Climate Scope3  (parallel lane; opens after Regulatory ships)
```

---

## Publication ladder

| Order | Venue | Deadline window | Status |
|---|---|---|---|
| 1 | arXiv preprint (methods paper) | — | Dispatched 9 December 2026; moderation pending |
| 2 | arXiv v2 revision | — | Dispatched 9 December 2026 |
| 3 | IEEE IJCNN 2027 | January – February 2027 | In preparation |
| 4 | ICLR 2027 / AAAI 2027 / IASEAI 2027 workshop | January – March 2027 | Scouting calls for papers |
| 5 | IEEE TNNLS extension | Rolling | Follows Shiremoot Regulatory ship |
| 6 | IEEE TAI multi-jurisdiction systems paper | Rolling | Follows Shiremoot Regulatory ship |
| 7 | Shiremoot Regulatory methods paper | 2027 target | Follows Shiremoot Regulatory ship |
| 8 | Shiremoot Fairness methods paper | 2027–2028 target | Follows Shiremoot Fairness ship |
| 9 | Shiremoot Stress methods paper | 2027–2028 target | Follows Shiremoot Stress ship |
| 10 | Shiremoot Forecasting methods paper | 2028 target | Follows Shiremoot Forecasting ship |
| 11 | Bank of England Staff Working Paper (Advisory practitioner note) | Rolling | Follows at least two sub-product ships |

A central BibTeX stub file for every paper is maintained at [`citation.bib`](citation.bib).

---

## Evidence compounding — RAEng Route 4 and Royal Society Global Talent

The programme's design places each sub-product as an independently defensible research contribution that compounds across two parallel UK endorsement routes:

- **Royal Academy of Engineering — Global Talent, Route 4** (application URN2026RAE0351, currently under evaluation). The applied-engineering framing — reference implementations, reproducibility artefacts, PRA-aligned regulatory evidence, continuous integration gates — maps directly to the Route 4 "exceptional promise" criteria.
- **Royal Society — Global Talent** (parallel application in preparation). The scientific-research framing — Q-MDP mathematical foundations, bootstrap-CI falsifiable hypothesis verification, publication ladder across IEEE / ACM / Royal Society venues — maps to the "world-leading research" criteria.

Every artefact in every sub-product repository is structured as sole-independent-contribution evidence. External pull requests on core modules are not accepted; contributions to tests, documentation, and scripts may be accepted at the discretion of the maintainer under a signed Contributor Licence Agreement.

---

## Research-integrity commitments

1. **Citation faithfulness.** Every empirical claim references its primary source; every regulatory claim references the supervisory document by number and section.
2. **Temporal correctness.** No document cites a future commit or a future publication as if it had landed.
3. **Abstention under uncertainty.** Where a hypothesis is not yet empirically verified, the document says so.
4. **Determinism attestation.** Every reported metric is reproducible byte-identically across two process launches on the same commit with the same seed.
5. **Research lineage reproducibility.** Dataset versions are pinned by SHA-256; hyperparameters are documented at the function signature; random seeds are fixed at module scope.
