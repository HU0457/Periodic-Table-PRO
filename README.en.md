<div align="center">
 <img src="./assets/logo.svg" alt="Periodic Table PRO Vector Logo" width="96" height="96" />
 <h1>Periodic Table PRO</h1>
 <p><strong>Single-file, zero-dependency, Material Design 3 interactive periodic table &amp; computational chemistry suite</strong></p>

 <p>
 <img src="https://img.shields.io/badge/Version-v1.5.0-2563eb?style=flat-square" alt="Version v1.5.0" />
 <img src="https://img.shields.io/badge/Design-Material%20Design%203-7c3aed?style=flat-square" alt="Material Design 3" />
 <img src="https://img.shields.io/badge/Elements-118-059669?style=flat-square" alt="118 Elements" />
 <img src="https://img.shields.io/badge/Isotopes-3%2C281-0891b2?style=flat-square" alt="3,281 Isotopes" />
 <img src="https://img.shields.io/badge/Equations-962-dc2626?style=flat-square" alt="962 Equations" />
 <img src="https://img.shields.io/badge/Glossary-342%20Terms-d97706?style=flat-square" alt="342 Glossary Terms" />
 <img src="https://img.shields.io/badge/Common%20Names-124-0d9488?style=flat-square" alt="124 Common Names" />
 <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" alt="MIT License" />
 </p>

 <p>
 <strong>Language &amp; Docs:</strong>
 <a href="./README.md">中文文档 (Chinese)</a> ·
 <strong>English Documentation (Current)</strong> ·
 <a href="./CHANGELOG.md">中文更新日志 (Primary)</a> ·
 <a href="./CHANGELOG.en.md">Changelog (EN)</a>
 </p>

 <p>
 <a href="#part-i-quick-start-simple-guide">Quick Start (Simple)</a> ·
 <a href="#part-ii-comprehensive-module-architecture">Five Core Modules</a> ·
 <a href="#part-iii-algorithms--frontend-engineering">Algorithms &amp; Engineering</a> ·
 <a href="#part-iv-compatibility--deployment">Compatibility</a>
 </p>
</div>

---

## Part I: Quick Start (Simple Guide)

### What Is Periodic Table PRO?
**Periodic Table PRO (`v1.5.0`)** is a complete chemistry toolbox packed into **one standalone `index.html` file**. No installation, no build pipeline, and no backend server—simply double-click `index.html` in any modern desktop or mobile browser.

### 3-Step Quick Start
1. **Unzip** `periodic-table-pro-v1.5.0.zip`.
2. **Open `index.html`** in Chrome, Edge, Safari, or Firefox.
3. **Host Online (Optional)**: Push all files to your GitHub repository's `main` branch and enable **Settings → Pages** (root folder).

### Highlights at a Glance
- **Periodic Table**: 118 elements with live `0 K – 6,000 K` phase transitions, rotating Bohr electron shells, visible emission spectra, persistent notes, and 2× HiDPI PNG card export (including your notes).
- **Search & Ranking List**: Multi-criteria filtering plus a sortable 118-element property ranking list across 8 physical metrics.
- **15 Reference Tables**: Solubility (6 solvents: Water, Ethanol, Methanol, Acetone, Glycerol, Pyridine), draggable pH indicators (global + per-bar), standard electrode potentials, 42 ion tests, and **962 audited chemical/ionic/electrode/thermochemical equations** with 17 distinct reaction-type badges.
- **Calculators & 6 Pro Tools**: **7 quantitative chemistry calculators** (including mouse & touch titration curve simulation), **Element Comparison** (remembers last pair), **3,281 Isotopes**, **342 Categorized Glossary Terms**, **124 Chemical Common Names**, and **Element Notes Hub**.

---

## Part II: Comprehensive Module Architecture

### Four-Layer Single-File Architecture

<p align="center">
 <img src="./assets/en/00-architecture.svg" alt="Periodic Table PRO 4-Layer Single-File Architecture" width="100%" />
</p>

1. **Embedded Offline Data Layer (`APP_DATA`)**: Self-contained JSON bundling `elements` (118 elements across Simplified Chinese, Traditional Chinese, English, and Latin), `isotopes` (3,281 nuclides), `terms` (342 categorized glossary entries), `commonNames` (124 curated trivial/common names), and `tables` (15 scientific tables including 962 `doc_equations` and 226 stoichiometric `reactions`).
2. **Computational Chemistry & Physics Engine**: Pure vanilla ES2020 numerical solvers with zero math library dependencies.
3. **Material Design 3 Expressive UI Layer**: M3 color tokens, `linear()` spring curves, WAAPI FLIP layout transitions, 5-level global font scaling, cross-browser M3 floating-pill scrollbars, and SVG inverse-matrix touch tracking.
4. **Export & Local Persistence Layer**: Offscreen 2× HiDPI HTML5 Canvas PNG export with dynamic note reflow + guarded `localStorage` state persistence.

---

### Module 1: Interactive Periodic Table & Element Detail Card

<p align="center">
 <img src="./assets/en/01-periodic-table.svg" alt="Module 1: Interactive Periodic Table and Element Detail Card" width="100%" />
</p>

- **IUPAC Long & 8-Group Short Form**: Single-row toolbar integrating layout toggle, cell metric dropdown, and instant search alongside the `0 K – 6,000 K` phase slider (with explicit `Room (298K)` preset).
- **Element Detail Modal (Auto Scroll-to-Top)**: Resets scroll position to top on every open/close; displays animated Bohr electron shells, compact visible emission spectrum strip (clicking opens a dedicated Spectrum Detail Dialog with relative line intensity bars, photon energy E in eV, and frequency ν in THz), localized crystal structures & magnetic orderings, NFPA 704 hazard diamond, personal notes, and 2× HiDPI PNG export (automatically including notes).

---

### Module 2: Advanced Multi-Dimensional Search

<p align="center">
 <img src="./assets/en/02-search.svg" alt="Module 2: Advanced Multi-Dimensional Search" width="100%" />
</p>

- Centered Material Design 3 filter bar combining keyword search (trilingual name, symbol, atomic number), segmented physical-state toggles, chemical family filter, and multi-property sorting.

---

### Module 3: 118-Element Multi-Property Ranking List (`List`)

<p align="center">
 <img src="./assets/en/03-lists.svg" alt="Module 3: 118-Element Multi-Property Ranking List" width="100%" />
</p>

- Full 118-element sortable ranking table across **8 quantitative properties** (Atomic Mass, Electronegativity, Density, Melting Point, Boiling Point, 1st Ionization Energy, Atomic Radius, and Discovery Year) via a segmented pill bar, dedicated ascending/descending pill toggle, and real-time keyword filter input, paired with unit-formatted values (including BCE years), proportional comparison bars, and direct click-through to each element's detail card.

---

### Module 4: 15 Interactive Chemistry Reference Tables

<p align="center">
 <img src="./assets/en/04-reference-tables.svg" alt="Module 4: 15 Interactive Chemistry Reference Tables and 962 Equations" width="100%" />
</p>

Viewport-locked desktop split layout (zero global scroll, independent M3 scrolling), adapted to all 5 text sizes:
1. **Solubility Table** (6 solvents: Water at 20 °C, plus anhydrous Ethanol, Methanol, Acetone, **Glycerol**, and **Pyridine** at 18–25 °C, with solution temperatures, clean qualitative grid badges, and exact g/100 g values shown on cell click)
2. **pH Indicators** (fixed-width global pH slider + independent per-indicator pH scrubbing)
3. **Metal Activity Series**
4. **Standard Electrode Potentials (E°)** (`Times New Roman` with crisp HTML `<sub>`/`<sup>`)
5. **Pauling Electronegativity** (ascending/descending toggle)
6. **Electron Shell Configurations** (118 elements, K–Q)
7. **Ionization Energies** (1st, 2nd, 3rd)
8. **Emission Spectra Index**
9. **Physical & Chemical Constants**
10. **Molecular Dipole Moments**
11. **Thermal Neutron Cross-Sections**
12. **Polycyclic Aromatic Hydrocarbons (14 PAHs)**
13. **Alkanes Physical Properties (8 Alkanes)**
14. **Qualitative Ion Tests (42 Cation & Anion Protocols)**
15. **Common Chemical & Ionic Equations (962 Audited Entries)**: 575 molecular + 298 ionic + 49 electrode + 40 thermochemical (ΔH) equations, verified for mass & charge balance, with inset focus-ring search, `△（加热）` notation, and **17 distinct reaction-type color badges** distinguishing **Oxidation** vs **Reduction** from left to right.

---

### Module 5: Calculators & 6 Pro Tools

<p align="center">
 <img src="./assets/en/05-calculators.svg" alt="Module 5: 7 Chemistry Calculators and 6 Pro Tool Modules" width="100%" />
</p>

1. **🧮 7 Practical Calculators**: Molar Mass (nested brackets, hydrates, extended keypad with `Mn, Ba, Au, Zn, Pb, 0, 1`, last-input memory), Concentration & Dilution (c₁V₁ = c₂V₂), Ideal Gas Law (PV = nRT), Mole Converter, Radioactive Half-Life Decay (labeled SVG plot), **Acid-Base Titration Curve Simulator** (7 systems incl. H₃PO₄ , 10 presets, exact charge-balance bisection, dpH/dV derivative peak, EP & Half-EP markers, amber tracker with floating tooltip, auto-matched indicator band, mouse + mobile touch scrubbing), and Chemical Reactions & Stoichiometry (226 balanced reactions).
2. **⚖️ Element Comparison**: Side-by-side comparison across 15 metrics; remembers the last 2 selected elements via `localStorage` (`pt_cmp_a`, `pt_cmp_b`).
3. **☢️ Isotope Library (3,281 Nuclides)**: Covers Z = 1 to Z = 118 with isotopic mass, natural abundance, half-life, and decay modes.
4. **📖 Chemistry Glossary (342 Terms · 6 Categories)**: Color-coded across Matter & Composition, Structure & Notation, Reaction Types, Fundamental Concepts, Lab & Apparatus, and Chemistry Branches with continuous-typing search, favorites, and random picker.
5. **🏷️ Chemical Common Names (124 Entries · 6 Categories)**: Maps everyday, mineral, reagent, and polymer trivial names to IUPAC names and formatted formulas (Daily & Medical, Salts & Alkalis, Acids & Oxides, Minerals & Gases, Organics & Reagents, Polymers & Plastics) with continuous-typing search.
6. **📝 Element Notes Hub**: Centralized view and management of all locally saved element notes.

---

## Part III: Algorithms & Frontend Engineering

- **Formula & Hydrate Parser (`parseFormula`)**: Splits hydrate tokens on `·`/`•` and evaluates arbitrarily nested `()`/`[]` stoichiometries via an explicit stack.
- **Exact Acid-Base Titration Solver (`solveTitration`)**: 54-iteration bisection over pH ∈ [0, 14] solving the full proton/charge-balance equation without weak-acid approximations, paired with central-difference differentiation and ±0.1% jump-range computation:

$$
\frac{\mathrm{d}\text{pH}}{\mathrm{d}V} \approx \frac{\text{pH}(V + \Delta V) - \text{pH}(V - \Delta V)}{2\Delta V}
$$

- **Spectroscopy Physics**: Computes photon energy (eV) and frequency (THz) with `380–750 nm` RGB mapping:

$$
E = \frac{hc}{\lambda} \approx \frac{1239.84193}{\lambda}\ (\text{eV}), \qquad \nu = \frac{c}{\lambda} \approx \frac{299792.458}{\lambda}\ (\text{THz})
$$

- **Core Analytical & Physical Equations** (dilution, ideal gas law, and radioactive decay):

$$
c = \frac{n}{V}, \qquad c_1 V_1 = c_2 V_2, \qquad PV = nRT, \qquad N(t) = N_0 \cdot 2^{-t/t_{1/2}}
$$

- **Cross-Browser M3 Floating-Pill Scrollbars**: Scopes `scrollbar-width`/`scrollbar-color` strictly to Firefox via `@supports not selector(::-webkit-scrollbar)` so Chrome 121+, Edge, and Safari render true inset rounded-capsule M3 scrollbars.
- **Pointer-Accurate SVG Scrubbing**: Uses `svg.getScreenCTM().inverse()` + `touch-action: none` + `setPointerCapture` for pixel-exact desktop and mobile touch tracking.
- **Persistent Input Focus**: Decouples search/filter bar DOM mounting from grid re-rendering in Glossary and Common Names so continuous typing and CJK IME never lose focus.
- **LocalStorage Keys**: `pt_lang`, `pt_theme`, `pt_style`, `pt_temp_unit`, `pt_decimals`, `pt_font_scale`, `pt_favs`, `pt_term_favs`, `pt_notes`, `pt_calc_hist`, `pt_last_formula`, `pt_cmp_a`, `pt_cmp_b`.

---

## Part IV: Compatibility & Deployment

| Browser / Platform | Minimum Version | Status | Verified Capabilities |
| :--- | :---: | :---: | :--- |
| Chrome / Edge | 100+ | ✅ Verified | `linear()` springs, WAAPI FLIP, M3 pill scrollbars, 2× PNG export |
| Safari (macOS / iOS) | 15.4+ | ✅ Verified | Touch titration scrubbing, `getScreenCTM()`, adaptive themes |
| Firefox | 100+ | ✅ Verified | Full SVG rendering, 5-level scaling, native thin scrollbar fallback |
| Mobile (`390px`) | iOS / Android | ✅ Verified | Zero horizontal overflow, full touch responsiveness |

---

## Versioning & License

- Follows [Semantic Versioning 2.0.0](https://semver.org/) starting from **`v1.0.0`**.
- Primary Changelog (Chinese): [CHANGELOG.md](./CHANGELOG.md) · English Changelog: [CHANGELOG.en.md](./CHANGELOG.en.md).
- Licensed under the [MIT License](./LICENSE).
