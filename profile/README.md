<div align="center">

<br>

<h1>OculoDx</h1>
<p><strong>Ophthalmic Signal Research</strong></p>

<br>

![Conditions](https://img.shields.io/badge/311_conditions-surveyed-0d1117?style=flat-square&color=2563eb)
![Families](https://img.shields.io/badge/40_condition_families-indexed-0d1117?style=flat-square&color=2563eb)
![Models](https://img.shields.io/badge/10_scoring_models-deterministic-0d1117?style=flat-square&color=2563eb)
![Signals](https://img.shields.io/badge/38_signals-processed-0d1117?style=flat-square&color=2563eb)
![Biomarkers](https://img.shields.io/badge/56_biomarkers-composite-0d1117?style=flat-square&color=2563eb)
![Access](https://img.shields.io/badge/access-invite--only-0d1117?style=flat-square&color=dc2626)

<br>

<sub>Research-only &nbsp;·&nbsp; Not for clinical use &nbsp;·&nbsp; Living document &nbsp;·&nbsp; Updated May 2026</sub>

<br>

</div>

---

## Mission

OculoDx documents how consumer mobile hardware — iPhone TrueDepth, LiDAR, ARKit — can be repurposed as a calibrated screening instrument for **311 ocular and neurological conditions**. The atlas pairs each condition with the evidence for what these sensors can recover, the evidence against, and the multi-modal signals that distinguish it from its differential diagnoses.

Phase-0 delivers **10 transparent, deterministic scoring models** — fully auditable, no opaque ML classifiers. Conditions without a Phase-0 model are explicitly flagged. What we know, what we suspect, and what we cannot yet say.

---

## The Signal Pyramid

Five measurement layers — from raw sensor capture through processed signals and composite biomarkers to condition probability scores. Each layer is computed deterministically from the one below.

<div align="center">

| Layer | Name | Count | Description |
|:---:|---|:---:|---|
| **L4** | Conditions | **311** | Clinical taxonomy across 40 condition families |
| **L3** | Scoring Models | **10** | Rule-based, transparent, fully auditable |
| **L2** | Biomarkers | **56** | Composite features derived from processed signals |
| **L1** | Processed Signals | **38** | Sensor-derived features with literature citations |
| **L0** | Sensors | **20** | Consumer mobile hardware (TrueDepth, LiDAR, ARKit) |

</div>

---

## Featured Conditions

A sample of the atlas — one entry per modality, each with its signal chain and detection probability.

<div align="center">

| Condition | ICD | Family | Detection | Phase-0 Model |
|---|:---:|:---:|:---:|:---:|
| [Scleral icterus](https://research.oculodx.ai) *(jaundice)* | R17 | systemic | **98%** | ✅ wired |
| [Corneal arcus](https://research.oculodx.ai) | H18.41 | cornea | **97%** | ✅ wired |
| [Aniridia](https://research.oculodx.ai) *(absent iris)* | Q13.1 | pupil | **98%** | ⏳ pending |

</div>

Each entry in the full atlas carries its required and auxiliary biomarkers, signal chain, evidence band, and detection probability. 311 entries total.

---

## Validation & Methodology

OculoDx applies a **T0–T3 validation framework** with evidence banding on every entry — distinguishing what is experimentally confirmed from what is theoretically grounded or clinically plausible.

- **Deterministic scoring only.** All 10 Phase-0 models are rule-based and fully auditable. No ML classifiers. No black boxes.
- **Evidence-annotated throughout.** All 38 L1 signals and 56 L2 biomarkers carry literature citations and validation tier annotations.
- **Honest coverage.** Conditions without a wired Phase-0 model are explicitly flagged. Phase-1 extends the inventory to Android and wearables; Phase-2 adds prospective cohort validation and ML-based scoring.

The first open taxonomy mapping 311 conditions to mobile sensors across five measurement layers.

---

## Access

OculoDx Research is **invitation-only**.

<div align="center">

| Reviewer Access | Researcher Access |
|---|---|
| For peer reviewers evaluating the methodology pre-publication. Time-bounded. | For scholars working on adjacent methodology who want to use the atlas in their own work. |
| [research@oculodx.ai](mailto:research@oculodx.ai) | [research@oculodx.ai](mailto:research@oculodx.ai) |

</div>

Already have credentials? &nbsp;→&nbsp; [Sign in to the research portal](https://research.oculodx.ai)

---

## Citation

```
OculoDx Research Team. (2026). OculoDx Condition Atlas and Signal Dictionary, Phase 0.
OculoDx, Inc. https://research.oculodx.ai
```

---

<div align="center">

<sub>© 2026 OculoDx, Inc. &nbsp;·&nbsp; Research-only &nbsp;·&nbsp; Not for clinical use &nbsp;·&nbsp; <a href="mailto:research@oculodx.ai">research@oculodx.ai</a></sub>

</div>
