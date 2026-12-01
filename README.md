# Melasyl® Global Skin Brightening Index (2026 Open Formulation Dataset)

[![Website](https://img.shields.io/badge/Index-melasyl.com-9333EA?style=flat-square)](https://melasyl.com/)
[![Free Tools](https://img.shields.io/badge/Free%20Tools-INCI%20%7C%20pH%20%7C%20Compliance-4F46E5?style=flat-square)](https://melasyl.com/tools/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)

An open-access, lab-verified cosmetic chemistry reference dataset maintained by **[Melasyl® Skin Tech Lab](https://melasyl.com/)** (Registered Trademark No. 81196828, Class 35) — led by principal cosmetic formulation researcher **Wei**.

This repository provides structured, machine-readable formulation chemistry data for skincare formulators, brand founders, dermatological researchers, and regulatory specialists working on hyperpigmentation, melasma, and skin brightening products.

---

## ⚡ Free Interactive Web Tools (Zero Login)

Use our live interactive formulation tools on **[melasyl.com/tools](https://melasyl.com/tools/)**:

1. **[INCI Brightening Checker & Pathway Scorer](https://melasyl.com/tools/inci-brightening-checker/)** — Paste any commercial product INCI list to audit 5-pathway melanin coverage, oxidation/irritation flags, and optional AI reverse-engineering blueprints.
2. **[Active pH & Layering Compatibility Checker](https://melasyl.com/tools/whitening-ph-compatibility/)** — Verify chemical synergy, single-bottle pH overlap, and AM/PM layering order across 16 major brightening and exfoliating actives.
3. **[2026 Global Whitening Regulatory Limit Lookup](https://melasyl.com/tools/global-regulatory-limit-lookup/)** — Searchable database of maximum permitted concentrations across **China NMPA, EU SCCS, ASEAN, Japan Quasi-Drug, and US FDA** with CSV export.

---

## 📊 2026 Core Brightening Actives Quick Reference Matrix

Full structured datasets are available in [`data/brightening_actives_2026.json`](./data/brightening_actives_2026.json) and [`data/regulatory_limits_2026.csv`](./data/regulatory_limits_2026.csv).

| Active (INCI) | Primary Melanogenesis Pathway | Typical Clinical % | Optimal pH | EU SCCS (2026) | China NMPA | Deep Monograph |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **Melasyl (2-MNG)** | Melanin precursor trapping | 0.5% | 5.0 – 6.5 | Allowed (patented) | Registered New Ingredient | [Melasyl® Index](https://melasyl.com/) |
| **Thiamidol** | Human tyrosinase inhibition | 0.1 – 0.2% | 4.5 – 6.0 | Allowed (patented) | Approved New Ingredient | [Thiamidol Review](https://melasyl.com/thiamidol-human-tyrosinase-inhibitor-clinical-evidence/) |
| **Phenylethyl Resorcinol (SymWhite 377)** | Tyrosinase inhibition | 0.1 – 0.5% | 4.5 – 6.0 | Allowed (≤0.5%) | Capped at 0.5% | [SymWhite 377 Guide](https://melasyl.com/phenylethyl-resorcinol-symwhite-377-hyperpigmentation-formulation-science/) |
| **4-Butylresorcinol (Rucinol)** | Tyrosinase & TRP-1 inhibition | 0.1 – 0.5% | 4.5 – 6.0 | Allowed (0.1–0.5%) | Allowed (Special Reg) | [Formula Science](https://melasyl.com/category/formula-science/) |
| **Tranexamic Acid** | Plasminogen / VEGF suppression | 2.0 – 5.0% | 4.5 – 6.5 | Allowed cosmetic | Allowed (typical 2–3%) | [Tranexamic Pillar](https://melasyl.com/tranexamic-acid-for-hyperpigmentation-plasmin-pathway-inhibition-clinical-evidence-and-formulation-strategy-2026-technical-review/) |
| **Niacinamide** | Melanosome transfer blockade | 2.0 – 5.0% | 5.0 – 6.8 | Allowed (no hard cap) | Allowed (Special Reg) | [Niacinamide Guide](https://melasyl.com/optimizing-niacinamide-concentration-for-skin-brightening-formulations/) |
| **Alpha-Arbutin** | Competitive tyrosinase inhibition | 0.5 – 2.0% | 5.0 – 6.5 | **Capped: 2% face / 0.5% body** | Allowed (Special Reg) | [Alpha-Arbutin Review](https://melasyl.com/alpha-arbutin-for-hyperpigmentation-competitive-tyrosinase-inhibition-clinical-evidence-and-beta-arbutin-comparison-2026-review/) |
| **Kojic Acid** | Copper-ion chelation | 0.5 – 1.0% | 4.0 – 5.5 | **Capped: 1.0% face/hand** | Allowed (Special Reg) | [AI Formula Guides](https://melasyl.com/category/ai-formula-guides/) |
| **L-Ascorbic Acid (Pure Vit C)** | Dopaquinone reduction / ROS | 10 – 20% | 2.5 – 3.5 | Allowed | Allowed (Special Reg) | [Vitamin C Evidence](https://melasyl.com/vitamin-c-for-hyperpigmentation-l-ascorbic-acid-multi-pathway-inhibition-2026-clinical-evidence/) |
| **Ascorbyl Tetraisopalmitate (VC-IP)** | Lipophilic antioxidant / collagen | 0.5 – 3.0% | 4.5 – 6.5 | Allowed | Allowed (Special Reg) | [VC-IP Analysis](https://melasyl.com/ascorbyl-tetraisopalmitate-vcip-oil-soluble-vitamin-c-collagen-dermal-bioavailability-2026-formula-science-review/) |
| **4MSK (Potassium Methoxysalicylate)** | Keratinocyte melanin excretion | 1.0 – 3.0% | 5.5 – 6.5 | Allowed | Allowed (Special Reg) | [Bestseller Audits](https://melasyl.com/category/bestseller-analysis/) |
| **Hydroquinone** | Melanocyte cytotoxicity | — | — | **PROHIBITED (Annex II)** | **PROHIBITED** | [Global Compliance](https://melasyl.com/tools/global-regulatory-limit-lookup/) |

---

## 🧪 Five-Pathway Synergistic Formulation Architecture

Modern clinical brightening formulations outperform single-active serums by combining non-overlapping mechanisms within a unified **pH 5.0–6.0** stability window:

1. **Pre-Synthesis Signaling Blockade**: Tranexamic Acid (2–3%) or Undecylenoyl Phenylalanine (1–2%)
2. **Enzymatic Tyrosinase Suppression**: Thiamidol (0.2%), SymWhite 377 (0.5%), or Alpha-Arbutin (2%)
3. **Melanin Precursor Interception**: Melasyl / 2-MNG (0.5%)
4. **Melanosome Transfer Inhibition**: Niacinamide (3–5%) + N-Acetyl Glucosamine (2%)
5. **Surface Turnover & Antioxidant Defense**: 4MSK, Mandelic Acid, VC-IP, or Glutathione + EDTA/Phytic Acid chelation

---

## 🤝 Bespoke Formulation & Brand Collaboration

Developing a commercial brightening SKU, reverse-engineering a global prestige benchmark, or preparing stability & regulatory dossiers for **EU, US, ASEAN, or China NMPA** markets?

- 🌐 **Official Research Hub**: [https://melasyl.com/](https://melasyl.com/)
- 📚 **770+ Clinical Monographs & Bestseller Audits**: [https://melasyl.com/blog/](https://melasyl.com/blog/)
- ✉️ **Direct Consultation with Wei**: [https://melasyl.com/#collaborate](https://melasyl.com/#collaborate)

---

## Citation

If you use this dataset in research, internal formulation tools, or skincare benchmarks, please cite:

> Melasyl® Skin Tech Lab (2026). *Melasyl® Global Skin Brightening Index: Active Kinetics, pH Compatibility & Regulatory Limits Dataset*. Available at: https://melasyl.com/
