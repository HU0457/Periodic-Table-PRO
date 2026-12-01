<div align="center">
  <img src="./assets/logo.svg" alt="Periodic Table PRO Logo" width="96" height="96" />
  <h1>Periodic Table PRO</h1>
  <p><strong>Single-file, zero-dependency, Material Design 3 interactive periodic table &amp; computational chemistry suite</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-v1.1.0-2563eb?style=flat-square" alt="Version v1.1.0" />
    <img src="https://img.shields.io/badge/Design-Material%20Design%203-7c3aed?style=flat-square" alt="Material Design 3" />
    <img src="https://img.shields.io/badge/Elements-118-059669?style=flat-square" alt="118 Elements" />
    <img src="https://img.shields.io/badge/Isotopes-3%2C281-0891b2?style=flat-square" alt="3,281 Isotopes" />
    <img src="https://img.shields.io/badge/Equations-962-dc2626?style=flat-square" alt="962 Equations" />
    <img src="https://img.shields.io/badge/Languages-ZH--CN%20%7C%20ZH--TW%20%7C%20EN-f59e0b?style=flat-square" alt="Trilingual" />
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
    <a href="#part-ii-comprehensive-technical-documentation">Detailed Technical Docs</a> ·
    <a href="#five-core-modules-illustrated">Five Core Modules</a> ·
    <a href="#engineering--implementation-details">Engineering Details</a>
  </p>
</div>

---

## Part I: Quick Start (Simple Guide)

### What Is Periodic Table PRO?
**Periodic Table PRO (`v1.1.0`)** is a complete chemistry toolbox packed into **one standalone `index.html` file**. No installation, no build pipeline, and no backend server—just double-click `index.html` in any modern desktop or mobile browser.

### 3-Step Quick Start
1. **Unzip** the release archive `periodic-table-pro-v1.1.0.zip`.
2. **Open `index.html`** directly in Chrome, Edge, Safari, or Firefox.
3. **Host Online (Optional)**: Push all extracted files to your GitHub repository's `main` branch and enable **Settings → Pages** (root folder) for instant web hosting.

### Key Highlights at a Glance
- **Explore 118 Elements**: Drag the temperature slider (`0 K – 6,000 K`) to watch elements change phase in real time. Click any element for rotating Bohr electron shells, visible emission spectra, persistent personal notes, and 2× HiDPI PNG card export (including your notes).
- **Instant Chemical Reference**: Browse **3,281 isotopes**, **242 glossary terms**, **15 interactive reference tables**, and **962 searchable chemical, ionic, electrode, and thermochemical equations** with **17 distinct color-coded reaction badges**.
- **Solve Chemistry Math**: 7 built-in calculators including molar mass with a quick keypad, dilutions, Ideal Gas Law, mole converter, half-life decay curve, 226-reaction stoichiometry, and an **interactive acid-base titration curve** with mouse and mobile touch scrubbing.
- **Built for Comfort**: Switch seamlessly between **English, Simplified Chinese, and Traditional Chinese**, toggle **Light/Dark mode**, and adjust across **5 global text sizes**.

---

## Part II: Comprehensive Technical Documentation

### System Architecture

<p align="center">
  <img src="./assets/en/00-architecture.svg" alt="Periodic Table PRO Single-File 4-Layer Architecture" width="100%" />
</p>

The application is engineered as a **zero-dependency, four-layer single-file web architecture**:
- **Embedded Offline Data Layer (`APP_DATA`)**: All datasets are compiled into an inline JSON payload (`118` elements across 3 locales + Latin, `3,281` nuclides, `242` glossary entries, `962` curated `doc_equations`, `226` balanced `reactions`, `42` ion tests, visible spectral lines, and `15` reference tables) requiring zero external APIs.
- **Computational Chemistry Engine**: Pure ES2020 solvers implementing recursive-descent formula & hydrate parsing, exact proton/charge-balance titration bisection, numerical first-derivative differentiation ($dpH/dV$), four-variable Ideal Gas Law solving, exponential decay kinetics, and photon energy conversion ($E = hc/\lambda$).
- **Material Design 3 UI & Expressive Motion Layer**: Implements M3 surfaces, Expressive `linear()` spring curves, Web Animations API (WAAPI) FLIP grid reflows, origin-aware dialogs, `requestAnimationFrame` animated counters, and `getScreenCTM().inverse()` SVG coordinate mapping.
- **Export & Local Persistence Layer**: Offscreen 2× HiDPI HTML5 Canvas PNG renderer (dynamically reflowing saved personal notes into the exported card) paired with guarded `localStorage` state persistence.

---

## Five Core Modules Illustrated

### Module 1: Interactive Periodic Table & Element Detail Card

<p align="center">
  <img src="./assets/en/01-periodic-table.svg" alt="Module 1: Interactive Periodic Table and Element Detail Card" width="100%" />
</p>

- **Long & Short Form in a Single-Line Toolbar**: Switch instantaneously between the **IUPAC 18-column Long Form** and **8-group Short Form**; layout toggle, cell metric dropdown, and quick-locate search bar align cleanly on a single row.
- **Dynamic Temperature Phase Solver (`0 K – 6,000 K`)**: Scrub the slider or tap `Room (298K)` / `1000K` / `3000K` to compare each element's melting ($T_m$) and boiling ($T_b$) points and update Solid / Liquid / Gas / Unknown indicators live across all 118 tiles.
- **Customizable Cell Metrics & Family Highlighting**: Display atomic mass, Pauling electronegativity, density, melting point, boiling point, or discovery year on every tile, and filter by 10 chemical families.
- **Element Detail Modal**:
  - **Rotating Bohr Electron Shells**: Animated K–Q shell electron orbitals matching each element's exact electron configuration.
  - **Visible Atomic Emission Spectrum (`380 – 750 nm`)**: Compact spectral line strip inside the modal; clicking opens a dedicated non-scrolling **Spectrum Detail Dialog** rendering relative line intensity heights, rainbow wavelength axis, photon energy ($E = hc/\lambda$ in eV), frequency ($
  u = c/\lambda$ in THz), and a scrollable spectral line table.
  - **Complete Property Profile**: Physical, atomic, thermodynamic, electromagnetic properties, NFPA 704 hazard diamond, dedicated Isotopes tab, and persistent Personal Notes.
  - **2× HiDPI PNG Card Export**: Renders a crisp 2× resolution PNG summary card; when personal notes exist for the element, the canvas dynamically expands to typeset and embed the notes into the single exported image.

---

### Module 2: Advanced Multi-Dimensional Search & Filtering

<p align="center">
  <img src="./assets/en/02-search.svg" alt="Module 2: Advanced Multi-Dimensional Search and Filtering" width="100%" />
</p>

- **Aligned Material Design 3 Filter Bar**: Search input, segmented physical-state buttons (All / Solid / Liquid / Gas), chemical family dropdown, and sort menu are strictly centered with zero ripple clipping or transition misalignment.
- **Compound Real-Time Filtering**: Combine keyword queries (name, symbol, atomic number across all 3 languages), physical state, and element family with instant updates.
- **Multi-Property Sorting**: Sort ascending or descending by atomic number, atomic mass, electronegativity, density, melting point, boiling point, or discovery year.

---

### Module 3: Isotope Library & Bilingual Chemistry Glossary (Lists)

<p align="center">
  <img src="./assets/en/03-lists.svg" alt="Module 3: Isotope Library and Chemistry Glossary" width="100%" />
</p>

- **3,281-Nuclide Isotope Database**: Covers $Z=1$ to $Z=118$ with nuclide notation, proton/neutron counts ($Z/N$), exact isotopic mass, natural abundance, half-life ($t_{1/2}$), and decay modes ($lpha, eta^-, eta^+$, EC, SF, Stable), with instant filtering.
- **242-Term Bilingual Chemistry Glossary**: Properly title-cased English entries paired with Chinese definitions (e.g., *Absolute Zero*, *Avogadro Constant*, *Pauli Exclusion Principle*) with live bilingual fuzzy search.

---

### Module 4: 15 Interactive Chemistry Reference Tables

<p align="center">
  <img src="./assets/en/04-reference-tables.svg" alt="Module 4: 15 Interactive Chemistry Reference Tables and 17 Distinct Badge Colors" width="100%" />
</p>

Desktop viewports use a **zero-global-scroll split layout** with independent sidebar and content scrolling, fully adapted to all 5 global text sizes:

| # | Reference Table | Data Scope & Interactive Capabilities |
| :-: | :--- | :--- |
| 1 | **Solubility Chart** | 4 selectable solvents (**Water, Ethanol, Diethyl Ether, Acetone**) with color-coded solubility states |
| 2 | **pH Indicators** | Supports both a **fixed-width global pH slider** and **independent per-indicator pH scrubbing** with live color transitions |
| 3 | **Metal Activity Series** | Reactivity ranking with reduction strength trends and displacement notes |
| 4 | **Standard Electrode Potentials ($E^\ominus$)** | Typeset in `Times New Roman` with crisp HTML `<sub>`/`<sup>` ionic charges (eliminating double-shrunk Unicode glyphs) |
| 5 | **Pauling Electronegativity** | One-click **ascending / descending** sort toggle with visual bars |
| 6 | **Electron Shell Configurations** | Full K–Q shell electron distribution for all 118 elements |
| 7 | **Ionization Energies** | 1st, 2nd, and 3rd ionization energies (kJ/mol) |
| 8 | **Emission Spectra Index** | Quick lookup of visible-spectrum emission wavelengths by element |
| 9 | **Physical & Chemical Constants** | CODATA fundamental constants ($N_A, R, F, h, c, k_B, e, m_e$) |
| 10 | **Molecular Dipole Moments** | Polar and nonpolar molecular dipole moments (Debye) |
| 11 | **Thermal Neutron Cross-Sections** | Nuclear scattering and absorption cross-section reference (barn) |
| 12 | **Polycyclic Aromatic Hydrocarbons** | 14 PAHs with formulas, molar masses, and physical constants |
| 13 | **Alkanes Table** | 8 fundamental alkanes with melting/boiling points and densities |
| 14 | **Qualitative Ion Tests** | 42 cation & anion identification protocols with reagents, observations, and interference notes |
| 15 | **Common Chemical & Ionic Equations** | **962 curated entries** (575 molecular + 298 ionic + 49 galvanic/electrolytic electrode + 42 thermochemical $\Delta H$ equations) with category tabs, instant search, and **17 distinct semantic badge colors** |

---

### Module 5: 7 Quantitative Chemistry Calculators & Simulators

<p align="center">
  <img src="./assets/en/05-calculators.svg" alt="Module 5: 7 Chemistry Calculators and Interactive Acid-Base Titration Curve" width="100%" />
</p>

1. **Molar Mass Calculator**: Parses nested brackets and hydrates (e.g., `CuSO4·5H2O`, `[Ag(NH3)2]OH`); includes an extended quick keypad (`Mn, Ba, Au, Zn, Pb, 0, 1`), remembers the last entered formula via `localStorage`, and reports elemental mass percentages.
2. **Concentration & Dilution**: Solves $c = n/V$, mass percentage conversions, and $c_1 V_1 = c_2 V_2$.
3. **Ideal Gas Law ($PV = nRT$)**: Solves for any missing parameter among $P, V, n, T$ with automatic unit conversions.
4. **Mole Converter**: Auto-populates molar mass $M$ on formula entry and links mass, moles, particle count ($N_A$), and STP gas volume ($22.414\ 	ext{L/mol}$).
5. **Radioactive Half-Life Decay**: Evaluates $N(t) = N_0 (1/2)^{t/t_{1/2}}$, decay constant $\lambda = \ln 2 / t_{1/2}$, and mean lifetime $	au$ alongside a labeled SVG decay plot.
6. **Acid-Base Titration Curve Simulator**:
   - **5 Titration Systems**: Strong acid–strong base, weak monoprotic acid–strong base, weak base–strong acid, diprotic acid, and triprotic acid ($	ext{H}_3	ext{PO}_4 + 	ext{NaOH}$), with **8 lab presets**.
   - **Exact Charge-Balance Bisection**: Solves exact pH at every titrant volume $V$ without weak-acid approximations, computing initial pH ($V=0$), equivalence point(s), $\pm 0.1\%$ jump range, and numerical $dpH/dV$ derivative peaks.
   - **Auto-Matched Indicator Band**: Automatically recommends the optimal indicator (colored to match the indicator's actual hue) while allowing manual switching to preview any indicator's transition band.
   - **Desktop Mouse & Mobile Touch Scrubbing**: Uses `svg.getScreenCTM().inverse()`, `touch-action: none`, and `setPointerCapture` for pixel-accurate tracking across desktop and mobile; renders an **amber tracking dot** clearly distinct from the **emerald equivalence point**.
7. **Chemical Reactions & Stoichiometry**: 226 atom-balanced reactions with automatic limiting-reagent identification and theoretical yield calculation.

---

## Engineering & Implementation Details

- **Material Design 3 Expressive Motion**: Uses CSS `linear()` spring curves and WAAPI FLIP animations with automatic `@media (prefers-reduced-motion: reduce)` fallback.
- **Scientific Formula Formatter (`formatChemHTML`)**: Converts numeric stoichiometry to HTML `<sub>`, normalizes Unicode ionic charges to crisp ASCII inside `<sup>`, supports reversible arrows `⇌`, and preserves fractional thermochemical coefficients (`1/2`, `25/2`).
- **Trilingual Localization (`zh` / `zh-TW` / `en`)**: Managed cleanly in Settings; `zh-TW` includes standard Traditional Chinese element nomenclature (`矽`, `鋁`, `氯`, `釕`, etc.).
- **5-Level Global Text Scaling**: Scales typography cleanly from XS to XL across desktop and `390px` mobile viewports with zero horizontal overflow.
- **LocalStorage Keys**: `pt_lang`, `pt_theme`, `pt_font_scale`, `pt_notes_<Z>`, and `pt_last_formula`.

### Browser Compatibility Matrix

| Browser / Platform | Minimum Version | Status | Verified Capabilities |
| :--- | :---: | :---: | :--- |
| Chrome / Edge | 100+ | ✅ Verified | `linear()` springs, WAAPI FLIP, 2× PNG export, 17-color badges |
| Safari (macOS / iOS) | 15.4+ | ✅ Verified | Touch titration scrubbing, `getScreenCTM()`, adaptive themes |
| Firefox | 100+ | ✅ Verified | Full SVG rendering, 5-level text scaling, `localStorage` |
| Mobile (`390px`) | iOS / Android | ✅ Verified | Zero horizontal overflow, full touch responsiveness |

---

## Versioning & License

- Follows [Semantic Versioning 2.0.0](https://semver.org/) starting from **`v1.0.0`**.
- Primary Changelog (Chinese): [CHANGELOG.md](./CHANGELOG.md) · English Changelog: [CHANGELOG.en.md](./CHANGELOG.en.md).
- Licensed under the [MIT License](./LICENSE).
