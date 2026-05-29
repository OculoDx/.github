# OculoDx GitHub Org README — Design Spec

**Date:** 2026-05-28
**Author:** Claude (brainstorming session)
**Target file:** `.github/profile/README.md`

---

## Overview

A GitHub organization profile README for OculoDx, a research-grade ophthalmic signal research company. The README lives in the special `.github` repository under `profile/README.md` and is rendered on the OculoDx GitHub organization page.

**Primary audience:** Researchers, peer reviewers, technical collaborators discovering the org on GitHub.
**Tone:** Credible research institution — serious, scientific, forward-thinking. Not a startup pitch.

---

## Approach

**Editorial/Scientific** — centered header with shields.io stat badges, HTML table signal pyramid as the visual centerpiece, compact featured-condition entries, methodology honesty note, and a dual-block access + citation footer.

No JavaScript, no animated SVGs, no opaque ML marketing. Every claim mirrors what is on the research portal.

---

## Section Breakdown

### 1. Header
- Centered HTML block
- OculoDx name (large) + tagline: "Ophthalmic Signal Research"
- Row of shields.io badges: 311 conditions · 10 models · 38 signals · 56 biomarkers · invite-only · updated May 2026
- Single-line disclaimer: "Research-only · Not for clinical use"

### 2. Mission
- Two tightened sentences from the abstract:
  - What: consumer mobile hardware as calibrated screening instrument for 311 ocular and neurological conditions
  - How: five-layer signal pyramid, evidence-banded, deterministic scoring — no opaque ML
- One-line honesty note: conditions without a Phase-0 model are explicitly flagged

### 3. Signal Pyramid
- Visual centerpiece
- HTML table: 5 rows (L4 → L0), each with layer label, name, count
- Top-down reading mirrors the pyramid diagram on the site
- Unicode block characters for visual weight

| Layer | Name | Count |
|---|---|---|
| L4 | Conditions | 311 |
| L3 | Scoring Models | 10 |
| L2 | Biomarkers | 56 |
| L1 | Processed Signals | 38 |
| L0 | Sensors | 20 |

### 4. Featured Conditions
- Three entries: Scleral icterus (R17 · systemic), Corneal arcus (H18.41 · cornea), Aniridia (Q13.1 · pupil)
- Each: condition name, ICD code, detection probability, model status (wired / not wired)
- Rendered as a compact HTML table

### 5. Validation & Methodology
- Short paragraph: T0–T3 validation framework and evidence banding
- Three bullet points:
  - Deterministic scoring — no opaque ML classifiers
  - All 311 entries annotated with evidence band and validation tier
  - Phase-0 hardware scope: iPhone TrueDepth, LiDAR, ARKit; downstream phases extend to Android, wearables, prospective cohort validation
- Positions OculoDx as citable, auditable methodology

### 6. Access & Citation
- Two-column HTML table
  - Left: Access — invite-only, reviewer path (time-bounded, pre-publication) and researcher path, email research@oculodx.ai
  - Right: Citation — formatted citation in a code block for easy copy-paste

---

## Implementation Notes

- All HTML must be valid GitHub Flavored Markdown HTML (no `<style>` blocks, no `<script>`)
- Shields.io badges use `flat` style and `#0a0a0a` label color to match dark professional look
- `<div align="center">` for header centering
- No external images beyond shields.io (no broken image risk)
- File path: `profile/README.md` inside the `.github` repo

---

## Out of Scope

- Animated header banners
- Dark/light mode switching
- Per-repository READMEs
- Portal content reproduction
