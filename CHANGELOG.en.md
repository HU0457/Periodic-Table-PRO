# Changelog (English)

> **Language:** [中文主版本 (Primary Changelog)](./CHANGELOG.md) · **English (Current)** · [Back to English README](./README.en.md)

All notable changes to **Periodic Table PRO** are documented here. Starting from **`v1.0.0`**, this project follows [Semantic Versioning 2.0.0](https://semver.org/).

---

## [v1.1.0] - 2026-11-30

### Added & Improved
- **Localized Crystal Structures & Magnetic Properties**: Added authoritative Chinese translations for all 13 crystal structures (`FCC`, `BCC`, `HCP`, `Diamond`, etc.) and 6 magnetic orderings (`Diamagnetic`, `Paramagnetic`, `Ferromagnetic`, `Antiferromagnetic`, etc.) across Element Detail Modals, Comparisons, and 2× PNG Exports.
- **Table 15 Equation Audit & Expansion (962 Entries)**:
  - Restored missing organic equations (including ethanol elimination, intermolecular dehydration to diethyl ether, ester hydrolysis, lipid saponification/hydrogenation, and phenol ionization).
  - Audited and corrected stoichiometric, charge-balance, and formula typos across the entire equation database.
  - Split generic redox labels into **Oxidation (`氧化反应`)** and **Reduction (`还原反应`)** based on the primary reactant's left-to-right oxidation state change, and standardized `△` conditions to `△（加热）`.
  - Enlarged equation typography (`text-lg sm:text-xl`) in Table 15.
- **Upgraded Titration Plot Display (Same Color Palette)**: Added clean plot frame, solid $dpH/dV$ derivative curve, inline equivalence point readout, full-height vertical amber tracker line with auto-clamped floating tooltip pill, and bottom horizontal legend.

---

## [v1.0.0] - 2026-11-30

### Added
- **Table 15 Complete 938-Equation Database**: Full coverage of inorganic, organic, ionic, galvanic/electrolytic electrode, and thermochemical ($\Delta H$) equations with category filtering, instant search, and factual errata corrections.
- **17 Distinct Reaction-Type Semantic Badge Colors**: Unique, non-repeating Light & Dark mode color palettes for all 17 reaction categories.
- **Trilingual Support (`zh` / `zh-TW` / `en`)**: Added Traditional Chinese with standard Traditional Chinese element names, unified under Settings; polished English Search UI and Title Case glossary entries.
- **5-Level Global Text Scaling**: Full XS–XL typography adaptation across desktop, reference table sidebars, and mobile viewports.
- **Interactive Acid-Base Titration Curve Simulator**: 5 systems (including triprotic $	ext{H}_3	ext{PO}_4$), 8 presets, $dpH/dV$ derivative peak, auto-matched indicator band with manual override, amber tracking dot distinct from emerald equivalence point, and full desktop mouse + mobile touch scrubbing.
- **Per-Indicator pH Scrubbing**: Table 2 supports independent pH dragging per indicator alongside the fixed-width global pH slider.
- **2× HiDPI PNG Element Card Export (with Notes)**: Replaces legacy export and automatically appends saved personal notes into the exported image.
- **Bespoke Material Design 3 Rounded-Rectangle Vector Icon**: Adaptive Light/Dark backgrounds and refined Sun/Moon theme toggle icons.
- **Unified Bilingual Illustrated Documentation**: Merged Chinese and English READMEs (each combining Quick Start + Comprehensive Technical Docs) with localized Chinese and English illustrations for all 5 core modules.

### Changed
- Standardized app version to **`v1.0.0`** across title, top app bar, Settings dialog, and exported PNG footer.
- Simplified Settings dialog footer to cleanly display version **`v1.0.0`**.
- Aligned Periodic Table controls onto a single row; labeled room temperature explicitly as `298K`; expanded Molar Mass quick keypad (`Mn, Ba, Au, Zn, Pb, 0, 1`) with last-input persistence; added ascending/descending sort toggle to Electronegativity table.

### Fixed
- Resolved Ideal Gas Law solver responsiveness, Search bar alignment & state-filter animation glitches, scrollable M3 dropdown menus, electrode potential superscript sizing, titration SVG coordinate mapping & mobile touch support, and removed redundant count suffixes from section headers.
