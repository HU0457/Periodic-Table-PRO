# Changelog (English)

> **Language:** [中文主版本 (Primary Changelog)](./CHANGELOG.md) · **English (Current)** · [Back to English README](./README.en.md)

All notable changes to **Periodic Table PRO** are documented here. Starting from **`v1.0.0`**, this project follows [Semantic Versioning 2.0.0](https://semver.org/).

---

## [v1.5.0] - 2026-12-06

### ✨ Added
- **Diprotic & Triprotic Weak Base Titration Systems**:
  - Expanded the Acid-Base Titration Simulator to **7 systems** by adding exact 54-iteration charge-balance solvers and species distributions for Diprotic Weak Bases (`Na₂CO₃` preset) and Triprotic Weak Bases (`Na₃PO₄` preset).
  - Synchronized all titration readouts (pH, pOH, volume, KPI cards, SVG labels, tooltip, and milestone table) to the global Calculator Decimal precision setting (`1–4` decimals).
  - Upgraded multi-equivalence milestone tables and KPI jump summaries to display every jump (`EP₁`, `EP₂`, `EP₃`) with proper italicized/subscripted `V_eq1`, `V_eq2`, `V_eq3` and `pK_a` / `pK_b` notation.

### 🐛 Fixed
- **Lanthanide/Actinide Category Filter Highlight Fix & Element Card Readability**: Fixed the `57–71` Lanthanide and `89–103` Actinide placeholder cells and row labels staying bright when filtering other families (e.g., Alkali Metals); enlarged all 5 Element Detail Card section headings and their body values for improved legibility.
- **Ionic & Chemical Equations Full Audit**:
  - Completed and corrected 23 truncated equations and conditions (including `3Cl₂ + 6KOH`, `4NH₃ + 3O₂`, `n(AlCl₃):n(NaOH) = 3:10`, `NaHSO₄ + Ba(OH)₂`, bleaching powder reactions, and C/P₄ thermochemical equations).
  - Eliminated 252 redundant `[Al] Al`-style duplicate element-symbol condition labels across ionic equations.

### ⚡ Performance & Size
- **MD3 Reference Table Styling & Expressive Spring Polish**: Upgraded Tables 3, 4, and 6–13 to Material Design 3 tonal surface-container hierarchy, semantic pill badges, and subscript headers while keeping Tables 1, 2, 5, 14, and 15 unchanged (with a soft MD3 warm-stone neutral badge for Table 1's solution temperature, 100% opaque sticky table headers with seamless edge-to-edge header fills across the scrollbar gutter and vertical thumbs starting strictly below the header row, fixed `E°` italic spacing in Table 4, and unified emerald-green styling for items 1–17 in Table 3); refined `--md-spring-spatial-fast` overshoot for smoother, more natural transitions.
- **Scroll Containment & Lossless Data Packing**: Added `overscroll-behavior: contain` on modals and scrollable lists; losslessly packed the 3,281-isotope table and interned repeated equation type strings with startup hydration, reducing single-file HTML size by another **64 KB** (~773 KB total) with 100% identical content and animations.

---

## [v1.4.0] - 2026-12-05

### ✨ Added
- **Titration Curve Precision, Scaling & Manual Tracker**: Scaled the Titration SVG canvas and all internal axis/annotation labels dynamically with the 5-level global font scale; enlarged parameter and KPI card headings with unified value typography; added a **manual volume input** to position the live tracker point; upgraded equivalence-point and curve tracker volumes to **2-decimal precision** and displayed explicit Half-Equivalence volume & pH labels directly on the chart.
- **1-Decimal Textbook Atomic Mass Mode & Clear History**: Added a **1-decimal** precision option in Settings that automatically applies standard textbook rounded atomic masses for 40 key elements (e.g., H=1, C=12, O=16, Cl=35.5, Fe=56, Cu=64, Rb=85.5, Ag=108; rounded integers for others) across the Periodic Table cells, Lists, and all calculators (with STP gas molar volume set to `22.4 L/mol`); added a one-click **Clear** button to Molar Mass recent history and dynamic **Favorite / Unfavorite** button state syncing.
- **6-Solvent Solubility Table (Glycerol & Pyridine) with Solution Temperature**:
  - Expanded the Solubility Table from 4 to **6 solvents** (Water, Ethanol, Methanol, Acetone, **Glycerol**, and **Pyridine**) with an explicit solution-temperature and solvent-property banner (20 °C for Water; 18–25 °C for anhydrous organic solvents, noting NaCl at 25 °C and NaI at 20 °C).
  - Integrated audited 14×19 Glycerol and Pyridine matrices showing measured `g/100 g` solubilities alongside threshold-colored qualitative classes (`Soluble >10`, `Moderately Soluble 1–10`, `Slightly Soluble 0.1–1`, `Insoluble <0.1`, `Hydrolyzes`, `Reacts`), with factual chemical corrections (H₂O miscible in pyridine, HNO₃ acid-base reaction in pyridine) and anomaly notes (CaSO₄, CuSO₄, AgCl).
- **Upgraded Temperature Controls (Manual Entry, 0 °C / 100 °C Presets & Deferred Refresh)**:
  - Upgraded Periodic Table and Search temperature pills into editable numeric inputs supporting direct manual entry in `K`, `°C`, or `°F`.
  - Added **`0 °C` (273.15 K)** and **`100 °C` (373.15 K)** preset buttons with strict 1:1 numerical parity between preset labels and displayed values across all three scales.
  - Moved the emphasized Search temperature pill immediately before the slider and deferred DOM refreshes until slider release (`onchange`) for smooth, lag-free dragging.

### ⚡ Performance & Size
- **Low-End Device Smoothness & Bundle Size Optimization**: Added CSS `content-visibility: auto` to large scrollable card lists/grids, `contain: layout style` to the 118 periodic table cells, and 110ms input debouncing on heavy text filters; losslessly removed unused legacy data, key-packed element/reaction tables with startup hydration, and minified CSS/comments (~67 KB smaller HTML with 100% identical text, features, and animations).

### 🎨 Documentation & Visual Assets
- **GitHub Math Formula Fixes**: Standardized inline and display LaTeX math formatting across both `README.md` and `README.en.md` for reliable GitHub rendering.
- **12 SVG Illustrations Upgraded**: Replaced the top-right Settings circle with a crisp vector gear icon across all UI mockups and enlarged card typography in `00-architecture.svg` (verified zero-overlap).

---

## [v1.3.0] - 2026-12-04

### Added
- **New Chemical Common Names Section (124 Curated Entries)**: Added a dedicated **🏷️ Common Names** tab between Chemistry Glossary and Element Notes in Pro Tools, organized into 6 color-coded categories (Daily & Medical, Salts & Alkalis, Acids & Oxides, Minerals & Gases, Organics & Reagents, Polymers & Plastics) with continuous-typing search, random picker, formatted chemical formulas, and verified bilingual descriptions (e.g., Alcohol/Ethanol, Vinegar Acid/Acetic Acid, Quicksilver/Mercury, Baking Soda, Aqua Regia, Dry Ice, Blue Vitriol, Formalin, PTFE, etc.).
- **Persistent Element Comparison Selection**: Saves and restores the last two compared elements via `localStorage` (`pt_cmp_a`, `pt_cmp_b`).

### Improved & Fixed
- **README & SVG Factual Audit and Technical Expansion**: Restored the authentic Periodic Table silhouette with larger typography in Module 1 SVG; corrected Module 3 (118-Element Property Ranking List), Module 4 (962 audited equations), and Module 5 (6 Pro Tools + Titration) illustrations and documentation; expanded mathematical and frontend engineering specifications.
- **Refined Chemical Reactions & Stoichiometry Layout**: Re-aligned category segmented buttons, search input, and type/scope selectors cleanly across desktop and narrow screens.
- **Fixed Table 15 Search Focus Ring Clipping**: Added container breathing room and switched `#eqTblSearch` to `focus:ring-inset` so the active focus outline is never clipped.

---

## [v1.2.0] - 2026-12-03

### Added & Improved
- **Material Design 3 Floating-Pill Scrollbars & Larger SVG Illustration Typography**: Upgraded all vertical and horizontal scrollbars to sleek M3 overlay-style pill thumbs with transparent tracks, primary-tint hover/active states, and zero legacy arrows across Chromium, Safari, and Firefox; enlarged typography across all 12 Chinese & English README SVG diagrams for better readability.
- **Categorized Chemistry Glossary with 6 Distinct Color-Coded Badges**: Organized the glossary into **Matter & Composition**, **Structure & Notation**, **Reaction Types**, **Fundamental Concepts**, **Lab & Apparatus**, and **Chemistry Branches** with category filter pills and distinct Light/Dark badges.
- **Expanded & Fact-Checked Glossary (342 Bilingual Terms)**: Integrated all terms from the chemistry terminology compendium plus high-frequency essentials (volumetric flask, Erlenmeyer flask, coordinate/hydrogen bonds, hybrid orbitals, Tyndall effect, Hess's law, etc.) with concise, verified bilingual definitions.

### Fixed
- **Chromium 121+ MD3 Scrollbar & Modal Scroll-Reset Fix**: Scoped `scrollbar-width`/`scrollbar-color` strictly to Firefox via `@supports not selector(::-webkit-scrollbar)` so Chrome/Edge/Safari render true M3 floating capsule scrollbars; reset Element Detail Modal scroll position to top on every open/close; rebuilt all 12 bilingual SVG illustrations with larger non-overlapping typography and restored the `v1.0.0` SemVer baseline in README.
- **Continuous Typing in Glossary Search**: Decoupled the search input from grid re-rendering so typing (including CJK IME composition) never loses focus.
- **Absolute Zero Factual Correction**: Corrected legacy Absolute Zero entry from `−273.16 °C` to the exact **`−273.15 °C` (`−459.67 °F`)**.
- **Element Modal Click Fix**: Updated `trCrys()` / `trMag()` to read `state.lang` via `t()`, resolving the element card click error.

---

## [v1.1.0] - 2026-12-01

### Added & Improved
- **Localized Crystal Structures & Magnetic Properties**: Added authoritative Chinese translations for all 13 crystal structures (`FCC`, `BCC`, `HCP`, `Diamond`, etc.) and 6 magnetic orderings (`Diamagnetic`, `Paramagnetic`, `Ferromagnetic`, `Antiferromagnetic`, etc.) across Element Detail Modals, Comparisons, and 2× PNG Exports.
- **Table 15 Equation Audit & Expansion (962 Entries)**:
  - Restored missing organic equations (including ethanol elimination, intermolecular dehydration to diethyl ether, ester hydrolysis, lipid saponification/hydrogenation, and phenol ionization).
  - Audited and corrected stoichiometric, charge-balance, and formula typos across the entire equation database.
  - Split generic redox labels into **Oxidation (`氧化反应`)** and **Reduction (`还原反应`)** based on the primary reactant's left-to-right oxidation state change, and standardized `△` conditions to `△（加热）`.
  - Enlarged equation typography (`text-lg sm:text-xl`) in Table 15.
- **Upgraded Titration Plot Display (Same Color Palette)**: Added clean plot frame, solid `dpH/dV` derivative curve, inline equivalence point readout, full-height vertical amber tracker line with auto-clamped floating tooltip pill, and bottom horizontal legend.

---

## [v1.0.0] - 2026-11-30

### Added
- **Table 15 Complete 938-Equation Database**: Full coverage of inorganic, organic, ionic, galvanic/electrolytic electrode, and thermochemical (`ΔH`) equations with category filtering, instant search, and factual errata corrections.
- **17 Distinct Reaction-Type Semantic Badge Colors**: Unique, non-repeating Light & Dark mode color palettes for all 17 reaction categories.
- **Trilingual Support (`zh` / `zh-TW` / `en`)**: Added Traditional Chinese with standard Traditional Chinese element names, unified under Settings; polished English Search UI and Title Case glossary entries.
- **5-Level Global Text Scaling**: Full XS–XL typography adaptation across desktop, reference table sidebars, and mobile viewports.
- **Interactive Acid-Base Titration Curve Simulator**: 5 systems (including triprotic H₃PO₄), 8 presets, `dpH/dV` derivative peak, auto-matched indicator band with manual override, amber tracking dot distinct from emerald equivalence point, and full desktop mouse + mobile touch scrubbing.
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
