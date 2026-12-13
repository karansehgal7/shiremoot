# Shiremoot

> **Shiremoot** is a research programme on governance-orchestrated artificial intelligence for auditable model risk management in Prudential Regulation Authority (PRA) supervised financial services. The name derives from Old English *scīr-gemōt* — the pre-Norman county assembly where Crown law, tax, and justice were administered at the regional level, and the institutional ancestor of modern English magistrates, Crown Courts, and the Bank of England's regional governance tradition. The same institutional standard — verifiable, auditable, accountable to a named supervisor — is applied to agentic AI decisions in UK regulated finance.

**This repository is the family landing page.** Shiremoot is a programme of independent sub-product research artefacts; each sub-product lives in its own repository and is developed as an independently publishable research contribution. The programme's institutional anchor is the Bank of England / Prudential Regulation Authority supervisory framework for artificial intelligence in UK financial services; its intellectual anchor is the broader published research of Karan Sehgal on uncertainty-aware machine learning for regulated decision-making.

**Author:** Karan Sehgal — Canterbury, Kent, United Kingdom — `K.Sehgal@kent.ac.uk`.
**Licence:** Proprietary — see `LICENSE`. © Karan Sehgal 2026. All rights reserved. Patent pending.

---

## Research question

> **How can an uncertainty-aware, verifiable AI governance framework — combining belief-state decision control (Q-MDP), calibrated neural risk estimation, deduplicated regulatory retrieval, and synthetic adversarial stress-testing — enforce Bank of England / PRA model risk compliance (SS1/23) and systemic stability without sacrificing operational efficiency?**

See [`research_programme.md`](research_programme.md) for the full programme structure, dependency graph, and publication ladder.

---

## Sub-product family

The Shiremoot family comprises eight planned sub-products, each with its own repository, research contribution, and publication target. A shared `shiremoot-core` library is planned for extraction once the code-reuse pattern across sub-products stabilises.

| Sub-product | Repository | Scope | Regulatory anchor | Status |
|---|---|---|---|---|
| **Shiremoot Finance** | [`karansehgal7/shiremoot-finance`](https://github.com/karansehgal7/shiremoot-finance) | Shielded Q-MDP policy control, four-layer gate, falsifiable hypothesis tests | PRA SS1/23 | ✅ **Shipped** (`v1.0.0-slice10`) |
| Shiremoot Regulatory | [`karansehgal7/shiremoot-regulatory`](https://github.com/karansehgal7/shiremoot-regulatory) | Memory-as-a-Model distillation + deduplicated RAG + GRPO over PRA/FCA/EBA/BoE corpora | PRA FS2/24 + FCA AI principles | 🟡 **Scaffold shipped** |
| Shiremoot Fairness | `karansehgal7/shiremoot-fairness` | AIF360-grade fairness audit + challenger-champion OOT validation | EU AI Act Art. 10 + FCA Consumer Duty | ⏸ Planned |
| Shiremoot Stress | `karansehgal7/shiremoot-stress` | Conditional WGAN-GP crisis-regime stress testing | PRA SS1/23 Principle 4 + IFRS 9 | ⏸ Planned |
| Shiremoot Cyber | `karansehgal7/shiremoot-cyber` | CP16/22 operational resilience + sovereign open-weight distillation | PRA CP16/22 + PRA SS2/21 | ⏸ Planned |
| Shiremoot Treasury | `karansehgal7/shiremoot-treasury` | FRN-mapped constrained liquidity optimisation + ACCA treasury governance | FSCS + ISA 315/540 | ⏸ Planned |
| Shiremoot Forecasting | `karansehgal7/shiremoot-forecasting` | Tiered time-series governance — ARIMA/SARIMA/Prophet/LSTM under SS1/23 Principles 2, 3, 4 | PRA SS1/23 time-series governance | ⏸ Planned |
| Shiremoot Advisory | `karansehgal7/shiremoot-advisory` | BoE / PRA / FCA regulatory consulting engagement framework | Multi-regime advisory surface | ⏸ Planned |

**Naming convention.** Family-level members are identified as *sub-products* in this landing page. Where a Shiremoot sub-product's own methods paper introduces internal structural labels, those labels are scoped to that paper and do not propagate to the family level. For example, the Shiremoot Finance methods paper uses *Pillar A / B / C / D* to describe the four-layer gate inside the shielded controller; that usage is immutable because the paper is arXiv-committed, and it does not collide with family-level sub-product identity.

A parallel programme — Shiremoot Climate — operates under the same parent brand against PRA SS3/19 (climate financial risk) and the ISSB / CSRD / TCFD disclosure frameworks. Climate planning opens after Shiremoot Regulatory ships; initial sub-products are Shiremoot Climate Core and Shiremoot Climate Scope3.

### Shared foundation

| Sub-product | Repository | Role |
|---|---|---|
| Shiremoot Core *(planned extraction)* | `karansehgal7/shiremoot-core` | Shared primitives — audit snapshot architecture, four-layer gate protocol, drift-detector interfaces, regime-splitter abstractions, bootstrap comparator, empirical runner skeleton. Extraction triggers at the Shiremoot Cyber sub-product (expected 2027), when the code-reuse pattern across sub-products has stabilised. |

---

## Compliance baseline

Every Shiremoot sub-product is held to a shared six-finding compliance baseline derived from ACCA and CA audit practice:

1. **Audit trail and reproducibility** — ISA 315/540 + PRA SS1/23 Principle 3
2. **Conceptual soundness versus over-parameterisation** — PRA SS1/23 Principle 4
3. **Synthetic-data circularity risk** — Generative adversarial networks + IFRS 9 Expected Credit Loss
4. **Q-MDP myopia in adversarial regimes** — POMDP literature + PRA SS2/21
5. **Third-party concentration risk** — PRA SS2/21 + PRA CP16/22
6. **SMF accountability and segregation of duties** — UK Senior Managers and Certification Regime

See the Shiremoot Finance repository's [`docs/research_scope.md`](https://github.com/karansehgal7/shiremoot-finance/blob/main/docs/research_scope.md) §5 for the full baseline specification, which applies verbatim across every sub-product in the family.

---

## Publication ladder

| Order | Venue | Paper | Status |
|---|---|---|---|
| 1 | arXiv preprint | *A Shielded Q-MDP Controller with Verifiable Audit Invariants for Partially Observable Decision Systems under PRA SS1/23* (Sehgal, 2026) | Dispatched 9 December 2026; identifier pending moderation announcement |
| 2 | IEEE IJCNN 2027 (conference) | Same methods paper, conference variant | Submission in preparation |
| 3 | ICLR / AAAI / IASEAI 2027 workshop | Compressed companion paper | Scouting calls for papers |
| 4 | IEEE TNNLS (journal) | Journal-length extension | After Shiremoot Regulatory ships |
| 5 | IEEE TAI (journal) | Multi-jurisdiction systems paper | After Shiremoot Regulatory ships |
| 6 | Shiremoot Regulatory methods paper | MeMo + deduplicated RAG + GRPO | 2027 target |
| 7 | Shiremoot Fairness methods paper | AIF360 financial services fairness | 2027–2028 target |
| 8 | Shiremoot Stress methods paper | WGAN-GP crisis-regime stress testing | 2027–2028 target |
| 9 | Shiremoot Forecasting methods paper — *Tiered Time-Series Forecasting under PRA SS1/23* | ARIMA/SARIMA/Prophet/LSTM governed suite | 2028 target |
| 10 | Bank of England Staff Working Paper | Shiremoot Advisory practitioner note | After at least two sub-product ships |

A central BibTeX stub file for every paper in the family is maintained at [`citation.bib`](citation.bib).

---

## Research anchors

- **Sehgal, K., 2026.** *A Shielded Q-MDP Controller with Verifiable Audit Invariants for Partially Observable Decision Systems under PRA SS1/23*. arXiv preprint (announcement pending). Reference implementation: [`shiremoot-finance`](https://github.com/karansehgal7/shiremoot-finance), release `v1.0.0-slice10`.
- **Sehgal, K. and Bhatti, K.N., 2026.** IEEE Cyber-AI 2026 paper (Submission #4554; accepted 18 June 2026) — Q-MDP framework for superposition-aware state orchestration.
- **Sehgal, K., 2026.** *Comparative Evaluation of Machine Learning Approaches for Minority-Class Financial Distress Prediction*. arXiv:2605.14067.
- **Sehgal, K., 2026.** *Auditable Climate Risk Intelligence from Fragmented ESG Data*. arXiv:2606.02604.
- **Littman, M.L., Cassandra, A.R., and Kaelbling, L.P., 1995.** Learning policies for partially observable environments: scaling up. *Proceedings of the Twelfth International Conference on Machine Learning* (ICML 1995), 362–370.
- BoE / PRA supervisory corpus: SS1/23, SS2/21, FS2/24, CP16/22, DP5/22, FS2/23, Financial Stability Report (November 2026), Artificial Intelligence in UK Financial Services (2026).

---

## Research-contribution framing

The Shiremoot programme is sole-authored research by Karan Sehgal. Each sub-product repository is structured as a sole-independent-contribution research artefact — external contributions to core modules are not accepted, and each repository carries its own research-programme narrative for independent reviewer verification. The programme's public artefacts are maintained for independent academic verification by peer reviewers at the venues to which papers in the programme are submitted, including IEEE IJCNN, IEEE TNNLS, IEEE TAI, ACM FAccT, and related trust, safety, and governance workshops.

---

## Correspondence

**Karan Sehgal** — Canterbury, Kent, United Kingdom.
Correspondence: `K.Sehgal@kent.ac.uk`.

For commercial licensing, evaluation access under non-disclosure agreement, or regulatory consulting engagements, please contact the author directly.

---

*The shire-moot preserved an eleventh-century institutional logic: that a decision of regional consequence must be made in the presence of a named supervisor, with a record that another body could later re-examine. Eleven centuries on, the same logic is what PRA SS1/23 asks of agentic artificial intelligence in regulated finance.*
