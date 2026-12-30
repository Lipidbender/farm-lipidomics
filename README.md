# ⚡ F.A.R.M. — Fragmentation Analysis & Regioisomer Matcher

[![Live App](https://img.shields.io/badge/Launch_F.A.R.M.-v1.0.0--alpha-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lipidbender.github.io/farm-lipidomics/)
[![Client-Side Only](https://img.shields.io/badge/Privacy-100%25_Browser_Local-10b981?style=for-the-badge)](#privacy--data-security)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-8b5cf6?style=for-the-badge)](#contributing)

**F.A.R.M.** is an open, zero-install, browser-based structural lipidomics toolkit for interpreting **EAD / EIEIO MS/MS** spectra of intact complex lipids. Paste a full 15-column SCIEX OS peak list (or any standard 2-column `m/z` + `Height` table) to resolve lipid class, *sn*-position regioisomers, double-bond (`C=C`) locations, and *cis*/*trans* stereochemistry.

👉 **[Launch F.A.R.M. Live in Your Browser](https://lipidbender.github.io/farm-lipidomics/)**

---

## Key Modules

| Tab | What It Does |
| :--- | :--- |
| **⚡ Full Elucidation (One-Go)** | Single-paste workflow for phospholipids & sphingolipids: verifies headgroup/isobar class, assigns *sn*-1/*sn*-2 regioisomers with purity ratio, localizes `C=C` bonds with a heuristic Prediction Rate (`0–95%`), renders a 2D glycerol model, and outputs LIPID MAPS 2020 shorthand. |
| **Radical Fragment Matcher** | Manual `-CH2` radical series matcher with an inline **Exact-Mass Precursor Calculator** (16 lipid classes across `[M+H]+`, `[M+Na]+`, `[M+NH4]+`), `ΔmDa` outlier filter, **`13C2` isotopologue guard** (`+2.0067 Da` vs. `+2.0157 Da`), `±1H` even-electron overlay, and **Single-Chain Anchor Helper** (`[MAG-H2O]+`, `RCO+`). |
| **Phospholipid SN1/SN2 Identifier** | Programmatic **44-chain library** (`12:0–24:1` acyls, `P-` plasmalogens, `O-` alkyl ethers, and `d18:1` / `d18:0` / `d18:2` / `d16:1` / `t18:0` sphingoid bases) computing `Cr-C1`, `C1-O`, `O-(C1=O)`, and `Cr-C3` losses with `ΔmDa`/`ppm` readouts and regioisomer purity bars. |
| **TG Regioisomerism** | Dedicated sodiated `[M+Na]+` triacylglycerol module matching *sn*-1/*sn*-3 and *sn*-2 diagnostic ions with relative-intensity noise filtering, odd-chain exclusion, `ΔmDa` outlier guards, interactive reference table highlighting, and LIPID MAPS 2020 `(sn-2)` notation. |
| **🧬 Cis/Trans (EIEIO)** | Implements the Baba et al. (2017) normalized intensity difference ($\overline{\Delta I}$) model with a **Zoomed Double-Bond Region Spectrum** (shaded H-loss at `n-1` & H-gain at `n+1`), `eKE` reference maps (`18:1` & `16:1`), **Multi-eKE `7.0 eV` linear extrapolation** for standard-free `% Trans` quantification, and automatic PUFA/high-eKE/Poisson guardrails. |
| **⚔️ C=C Blade Slicer** | Quick EAD collision-cell arcade mini-game while your LC-MS run finishes. |
| **📖 Tutorial & Help** | Built-in 5-step walkthrough, tab guide, FAQ, and one-click example demos (`PE 34:2`, `PC 34:1`, `TG 52:4`, `POPC cis`, `DEPC trans`, `Cow Milk SM`). |

---

## Quick Start

1. Open **[https://lipidbender.github.io/farm-lipidomics/](https://lipidbender.github.io/farm-lipidomics/)**.
2. Try any built-in demo (such as **`⚡ Load PE 34:2 Example`**) or paste your own MS/MS peak table directly from **SCIEX OS** (all 15 columns, with or without headers) or as 2-column `m/z` + `Height` data.
3. Export results via **📋 Copy LIPID MAPS**, **📥 Export CSV**, **📷 Save PNG**, or **🖨️ Printable Report (PDF)**.

---

## Privacy & Data Security

F.A.R.M. is a **100% client-side** static HTML/JavaScript application. All parsing, mass matching, plotting, and report generation run locally inside your browser—**no spectral data is ever uploaded or transmitted to any external server.**

---

## Contributing

**All contributions are warmly welcome!** Whether you are a lipidomics scientist, mass spectrometrist, student, or developer, you can help improve F.A.R.M. by:

* **Opening an Issue** to report bugs, parser quirks, or unexpected mass offsets (please include an anonymized peak list snippet and expected structure).
* **Sharing real EAD/EIEIO test spectra** (PUFAs, ether/plasmalogen lipids, sphingolipids, or authentic *cis*/*trans* standards across `7–15 eV`) to refine scoring weights and calibration curves.
* **Submitting Pull Requests** for new lipid classes, fragmentation rules, or UI improvements.

---

## Scientific References

Fragmentation rules, stereochemistry models, and shorthand conventions are derived from:

1. Campbell, J.L.; Baba, T. Near-Complete Structural Characterization of Phosphatidylcholines Using Electron Impact Excitation of Ions from Organics. *Analytical Chemistry* **2015**, 87(11), 5837–5845. [DOI: 10.1021/acs.analchem.5b01460](https://doi.org/10.1021/acs.analchem.5b01460)
2. Baba, T.; Campbell, J.L.; Le Blanc, J.C.Y.; Baker, P.R.S. Structural Identification of Triacylglycerol Isomers Using Electron Impact Excitation of Ions from Organics (EIEIO). *Journal of Lipid Research* **2016**, 57(11), 2015–2027. [DOI: 10.1194/jlr.M070177](https://doi.org/10.1194/jlr.M070177)
3. Baba, T.; Campbell, J.L.; Le Blanc, J.C.Y.; Baker, P.R.S. Distinguishing Cis and Trans Isomers in Intact Complex Lipids Using Electron Impact Excitation of Ions from Organics Mass Spectrometry. *Analytical Chemistry* **2017**, 89(14), 7307–7315. [DOI: 10.1021/acs.analchem.6b04734](https://doi.org/10.1021/acs.analchem.6b04734)
4. Baba, T.; Campbell, J.L.; Le Blanc, J.C.Y.; Baker, P.R.S.; Ikeda, K. Quantitative Structural Multiclass Lipidomics Using Differential Mobility: Electron Impact Excitation of Ions from Organics (EIEIO) Mass Spectrometry. *Journal of Lipid Research* **2018**, 59(5), 910–919. [DOI: 10.1194/jlr.D083261](https://doi.org/10.1194/jlr.D083261)
5. Liebisch, G. et al. Update on LIPID MAPS Classification, Nomenclature, and Shorthand Notation for MS-Derived Lipid Structures. *Journal of Lipid Research* **2020**, 61(12), 1539–1555. [DOI: 10.1194/jlr.S120001025](https://doi.org/10.1194/jlr.S120001025)

---

## Disclaimer

This application is **not** an official product of SCIEX, nor is it endorsed or supported by SCIEX. It was independently developed by **Çağakan Özbalcı** for research and educational utility. Neither SCIEX nor the developer assumes any responsibility or liability for any errors, inaccuracies, omissions, or consequences resulting from the use of this software.
