# EducateVLSI — Project Implementation & Progress Tracker

> **Document Purpose**: Real-time record of completed milestones, ongoing enhancements, architectural decisions, and feature backlog for the **EducateVLSI Silicon Academy & Physical Design Workstation**.  
> **Last Updated**: December 21, 2026  
> **Status**: **Phase 8 Complete — Firebase Auth (Google & Email), TCL Practice Lab (Fullscreen), Content Gating, PDF Protection, Odoo Removal & Full PWA Support**

---

## 📊 High-Level Implementation Dashboard

| Dimension | Target Metric | Current Status | Progress |
| :--- | :--- | :--- | :---: |
| **Firebase Auth & Gating** | Google + Email/Pass, Protected Labs | Real Firebase Auth v10 + Full Gating | `[██████████] 100%` |
| **TCL Terminal Practice Lab** | Live Shell, EDA Mock, 8 Labs, Fullscreen | 8/8 Challenges + Nav Link + Fullscreen | `[██████████] 100%` |
| **PWA Web App Support** | Manifest, SW, Icons, Install Banner | 100% Implemented & Live Verified | `[██████████] 100%` |
| **Workstation Mobile UI/UX** | Fluid Grids, Bottom Sheets, Non-Overlap Chips | 100% Implemented & Tested | `[██████████] 100%` |
| **Ergonomic Theming & Nav** | Warm Ivory Paper, Fixed Compact Nav, 1-Line Brand | 100% Implemented & Tested | `[██████████] 100%` |
| **Silicon Studio Interactive GUI** | 5 Analytical EDA & Physics Simulators | 5/5 Live Simulators | `[██████████] 100%` |
| **Firebase Cloud Hosting** | Google Global Edge CDN Deploy | 100% Live: `educate-vlsi.web.app` | `[██████████] 100%` |
| **Silicon Study Vault** | 25 Online Assets (`LMS_ICC` & `LMS_PD` offline) | 25/25 Online Assets Linked | `[██████████] 100%` |
| **'LEARN' Academy & Studio** | 6 Tracks, 25 Lessons, 125 Study Tabs | 25/25 Deep Lessons + 5 Studio GUIs | `[██████████] 100%` |
| **Interview Flashcards** | 74 ASIC/PD Cards with 3D Flip | 74/74 Live + Persistence | `[██████████] 100%` |
| **Live PD Calculators** | 12 Mathematical EDA Engines | 12/12 Real-Time Calculators | `[██████████] 100%` |
| **EDA Debug Center** | 12-Stage Triage & 10-Point Priority | 10-Point Sequence + Signatures | `[██████████] 100%` |
| **SEO & Search Indexing** | Meta, OG, Twitter, Schema & Sitemap | 100% Implemented & Validated | `[██████████] 100%` |
| **TCL Script Generator** | Flow-Based Automation Scripts | 4 GDSII Script Stages | `[██████████] 100%` |
| **Tapeout Checklists** | Signoff Verification Matrix | 6 Stages, 30+ Signoff Checks | `[██████████] 100%` |
| **Zero-CORS Offline Support** | Native `file://` & HTTP Server | Verified on Port 8088 & Local | `[██████████] 100%` |

---

## 🎯 Milestone History & Completed Work

### Phase 1: Ingestion, Analysis & Asset Modernization
- [x] **Benchmark Reverse-Engineering & Gap Analysis**:
  - Conducted deep-dive analysis of industry reference benchmark (`shivas-pd-hub.lovable.app`).
  - Scraped and cataloged 18+ sub-routes, identifying UX gaps, lack of foundational ECE theory, and opportunities for superior dark-mode workstation aesthetics.
  - Formulated complete architecture report (`shivas_pd_hub_deep_dive_analysis.md`).
- [x] **Asset Consolidation & Organization**:
  - Organized official `@EducateVLSI` branding, high-resolution channel banners, logos, and watermarks into dedicated `d:\EducateVLSI\assets` structure.
  - Ingested technical PDF guides into `assets/docs/`.
- [x] **74-Card Interview Flashcard Migration**:
  - Ingested raw `flashcards.csv` into a structured, validated JSON dataset (`data/flashcards.json`).
  - Embedded data directly into `app.js` to eliminate browser CORS restrictions when loading via `file:///`.

---

### Phase 2: Professional VLSI Workstation UI & 'LEARN' Academy
- [x] **Semiconductor Obsidian Design System (`styles.css`)**:
  - Implemented high-contrast, eye-strain-reducing palette (`#030712` base, electric cyan `#00f2fe`, violet `#8b5cf6`, emerald `#10b981`).
  - Added glassmorphic cards (`backdrop-filter: blur(16px)`), interactive glowing borders, and smooth hover micro-animations.
  - Implemented `.vlsi-workstation-bar` top ribbon displaying live PDK targets (`TSMC N7 / SkyWater 130nm`), timing corners, and EDA readiness indicators.
- [x] **'LEARN' Academy Curriculum Engine (`app.js` & `index.html`)**:
  - Injected complete 6-track, 24-lesson comprehensive syllabus spanning foundational ECE to 3nm GAA and advanced 2.5D/3D chiplets.
  - Built interactive track navigation bar (`#learnTrackTabs`) with dynamic badge counters.
  - Integrated real-time full-text search filter (`#learnSearchInput`) across lesson titles, summaries, and keywords.
  - Implemented interactive study notes modal drawer (`#lessonModalBackdrop`):
    - Governing mathematical formula callouts with syntax highlighting.
    - Deep-dive semiconductor theory and physical mechanisms.
    - Physical Design practitioner practical tips and gotchas.
    - 72+ verified interview Q&A blocks with detailed technical solutions.
  - Added individual lesson progress tracking (`Mark as Studied`) with automated `localStorage` persistence.
- [x] **Live Calculation Engines (Phase 2 Suite - 8 Calculators)**:
  - Standardized formulas: Die Area, Setup Slack, Hold Slack, IR Drop, Clock Skew, Decap Sizing, $F_{max}$, and Antenna Ratio.
- [x] **Production TCL Script Builder**:
  - Generates syntax-checked scripts for floorplan, power mesh, placement, CTS, and routing with clipboard copy functionality.
- [x] **Tapeout Signoff Checklists**:
  - Added multi-stage verification checklists with live completion percentages and automated signoff readiness badges.

---

### Phase 3: Silicon Study Vault & Deep EDA Tool Integration (`D:\EducateVLSI\Study`)
- [x] **Ingestion & Deep Analysis of `D:\EducateVLSI\Study` Repository**:
  - Read and analyzed all 24 technical course assets in `D:\EducateVLSI\Study`:
    - **5-Day Foundation Masterclass** interactive HTML modules (CMOS Physics, Sequential Logic, Power & Verilog, Logic Synthesis, Static Timing Analysis).
    - **10-Day Phase 2 Advanced Physical Design Series** interactive HTML labs (Fundamentals & File Ecosystem, Floorplan/Power/Placement OpenROAD lab, CTS/Routing/STA/Signoff).
    - **Master LMS Textbooks, Lab Manuals & Handbooks** (22.7 MB `LMS_PD_Notes.pdf`, 5.3 MB `LMS_ICC_Lab_Manual.pdf`, 14.6 MB `Blueprint_to_Silicon.pdf`, 4.9 MB `LMS_Input_Files_FloorPlan.pdf`, 3.3 MB `DigitalDesign-CombinationalLogic.pdf`, `Tcl_Presentation.pdf`, `The_Digital_Engineer_s_Toolkit.pdf`, `linux_notes.pdf`, `vim-commands-cheat-sheet-by-pnap.pdf`, `cmos.pdf`, `vlsi-design.pdf`, `PD_Adv_Inputs_class.pdf`, `PD_Adv_Presentatrion.pdf`).
    - **Reference Extractions**: `shivas-pd-hub-extracted-content.md` (12-stage debug matrix, 35 EDA calculators).
    - **Video Masterclasses**: `ASIC_Design_Flow.mp4` (36.2 MB), `The_Engineer_s_Toolkit.mp4` (31.9 MB).
- [x] **Silicon Study Vault UI Implementation (`#study-vault`)**:
  - Created dedicated top-level workstation section with category filter tabs:
    - **All Materials** (24 assets)
    - **5-Day Foundations** (5 interactive HTML masterclasses)
    - **Phase 2 PD Series** (3 advanced RTL-to-GDSII laboratories)
    - **LMS Guides & PDFs** (14 textbooks, ICC lab manuals, and slide decks)
    - **Video Toolkits** (2 comprehensive video tutorials)
  - Implemented dynamic live search (`#studySearchInput`) filtering title, description, and metadata tags simultaneously.
  - Implemented card rendering engine supporting HTML labs, PDF handbooks, Markdown reference docs, and MP4 video tutorials.
- [x] **Expansion of Live PD Calculators Suite (8 → 12 Live Engines)**:
  - Added **Calculator 9: Clock Uncertainty Budget** ($\text{Jitter} + \text{Skew} + \text{Margin}$).
  - Added **Calculator 10: Interconnect Wire Resistance & Elmore $0.69RC$ Delay**.
  - Added **Calculator 11: Decap Capacitor Charge Reservoir Sizing** ($\Delta Q / \Delta V$).
  - Added **Calculator 12: Crosstalk Coupling Delay Penalty** ($\Delta t \approx 0.69 R_{dr} \cdot (C_g + M \cdot C_c)$).
- [x] **EDA Debug Center Expansion & 10-Point Priority Triage**:
  - Integrated the industry-standard 10-point debug priority hierarchy:
    1. Connectivity & Netlist Syntax
    2. Floorplan & Macro Placement
    3. Power Grid & PG Straps
    4. Congestion & Pin Density
    5. Setup Timing (Max Delay)
    6. Hold Timing (Min Delay)
    7. Design Rule Violations (DRVs)
    8. Signal Integrity (SI) & Crosstalk
    9. IR Drop & Dynamic Voltage Drop (DVD)
    10. Physical Signoff (DRC/LVS/ERC)
  - Real tool error signatures from Innovus (`ENCPL-1234`), Voltus (`VOLT-8801`, `VOLT-9002`), ICC2 (`ICC2-4501`), PrimeTime (`PT-2201`), and Calibre (`LVS-101`, `DRC-M2.SP`).

---

### Phase 4: Production SEO, Schema.org JSON-LD & Remote Synchronization
- [x] **Search Engine Optimization (SEO) Architecture**:
  - Comprehensive primary metadata: canonical link, robot indexing directives, optimized title, keyword density, and description.
  - **OpenGraph Protocol**: Rich social sharing cards (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`, `og:site_name`, `og:locale`).
  - **Twitter / X Large Cards**: `twitter:card`, `twitter:site`, `twitter:creator`, `twitter:title`, `twitter:description`, `twitter:image`.
  - **JSON-LD Structured Data (Schema.org)**:
    - `@type: WebSite` (Site identity & publisher links to YouTube)
    - `@type: WebApplication` (Feature list, browser requirements, free pricing)
    - `@type: Course` (Curriculum structure, 40-hour workload, online course instance)
  - **Search Engine Crawling Infrastructure**:
    - Created `sitemap.xml` mapping the root workstation, all 8 interactive HTML labs, and master LMS PDF guides.
    - Created `robots.txt` granting full crawl permissions and declaring sitemap endpoint.
- [x] **Direct Web Repository Packaging & Remote Push**:
  - Re-anchored Git repository directly at `D:\EducateVLSI\WebPage` for seamless Firebase Hosting and GitHub Pages zero-build compatibility.
  - Converted `study/` to a permanent tracked directory containing all 24 course assets (43 files, 135 MB total, 0 files exceeding 100 MB).
  - Pushed to remote: **`https://github.com/Vishnu-000/EducateVLSI`** on branch `main`.

---

### Phase 5: Live Production Deployment on Google Firebase Edge CDN
- [x] **Zero-Config Firebase Hosting Deployment**:
  - Initialized and deployed project `educate-vlsi` using Google Firebase CLI (`firebase deploy --only hosting`).
  - Global edge CDN distribution live across worldwide points-of-presence.
  - Primary Production Domain: **`https://educate-vlsi.web.app`** (HTTP 200, Verified).
  - Secondary Mirror Domain: **`https://educate-vlsi.firebaseapp.com`** (HTTP 200, Verified).
- [x] **Full Static Asset Ingestion & Route Verification**:
  - Live Interactive Lab: `https://educate-vlsi.web.app/study/day1_cmos_foundations.html` (HTTP 200 OK, 68 KB verified).
  - Live LMS Laboratory PDF Manual: `https://educate-vlsi.web.app/study/LMS_ICC_Lab_Manual.pdf` (HTTP 200 OK, 5.3 MB verified).
  - Configured zero-rewrite rule in `firebase.json` so that all static `/study/*` labs, manuals, and PDFs serve directly with native MIME types (`text/html`, `application/pdf`).
- [x] **Navigation Bar & Layout Polish**:
  - Refactored cluttered 11-link navbar into 5 core high-impact links + responsive "EDA Tools ▾" dropdown menu.
  - Added slide-out mobile drawer with click-outside and `Escape` key dismissal in `app.js`.
  - Bounded floating tech badges safely inside `.hero-card-glow` to eliminate horizontal scrollbar page jitter.

---

## 📚 Curriculum Implementation Breakdown ('LEARN' Academy)

Every module contains an executive summary, governing mathematical formulas, deep-dive theory, practitioner tips, and 3 verified interview questions:

| Track | Module ID | Lesson Title | Status | Formula / Key Concept |
| :--- | :--- | :--- | :---: | :--- |
| **Track 1: ECE & Physics** | `ece-pn` | Semiconductor Physics & PN Junction Diodes | ✅ Complete | $V_0 = V_t \cdot \ln(N_A N_D / n_i^2)$ |
| | `ece-mosfet` | MOSFET Transistor Physics & Second-Order Effects | ✅ Complete | $I_{DS,sat} = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS}-V_{TH})^2(1+\lambda V_{DS})$ |
| | `ece-cmos-inv` | CMOS Inverter & Voltage Transfer Characteristics | ✅ Complete | $P_{total} = \alpha C_L V_{DD}^2 f + I_{sc}V_{DD} + I_{leakage}V_{DD}$ |
| **Track 2: Digital Logic** | `dig-comb` | Combinational Datapaths & Arithmetic Adders | ✅ Complete | Logical Effort $g$, Ripple vs CLA vs Brent-Kung |
| | `dig-seq` | Sequential Logic: Latches vs. Flip-Flops | ✅ Complete | $\text{MTBF} = \frac{e^{t_r/\tau}}{T_0 f_{clk} f_{data}}$ |
| | `dig-cdc` | Clock Domain Crossing (CDC) & Sync | ✅ Complete | 2-FF Sync, Pulse Sync, Gray-code Async FIFO |
| | `dig-verilog` | Synthesizable Verilog HDL & Best Practices | ✅ Complete | Blocking vs. Non-blocking, ICG insertion |
| **Track 3: ASIC Flow** | `fe-synth` | Logic Synthesis & Technology Mapping | ✅ Complete | GTECH netlist, Timing-driven mapping |
| | `fe-sdc` | Synopsys Design Constraints (SDC) Decoded | ✅ Complete | `create_clock`, `set_input_delay`, False Paths |
| | `fe-lib` | Timing Models: Liberty (.lib) Files | ✅ Complete | NLDM vs CCS vs ECSM, 7x7 Lookup Tables |
| | `fe-lef` | Physical Abstraction: LEF & DEF Specs | ✅ Complete | Technology LEF, Macro Pins, Obstructions |
| **Track 4: Physical Design** | `be-fp` | Floorplanning, Die Area & Aspect Ratio | ✅ Complete | Core Utilization, Aspect Ratio, IO Bump Array |
| | `be-macros` | Macro Placement Guidelines & Halos | ✅ Complete | Dataflow orientation, Keepout halos, Channel pitch |
| | `be-power` | Power Planning & Power Delivery Network (PDN) | ✅ Complete | PG Rings, Top-metal straps, IR drop budget |
| | `be-place` | Standard Cell Placement & HFNS | ✅ Complete | Analytical placement, Legalization, Congestion |
| | `be-cts` | Clock Tree Synthesis (CTS) & Skew | ✅ Complete | H-Tree vs Mesh, Non-Default Routing (NDR) |
| | `be-route` | Global & Detailed Routing, DRC & Antenna | ✅ Complete | Gcells, Track assignment, Antenna diodes |
| **Track 5: Signoff & SI** | `so-sta` | Static Timing Analysis (STA) & MCMM | ✅ Complete | Setup/Hold, CRPR, OCV derates, Jitter |
| | `so-si` | Signal Integrity (SI), Crosstalk & Glitch | ✅ Complete | Miller capacitance $C_c$, Aggressor-victim delay |
| | `so-drc` | Physical Verification: DRC, LVS & Antenna | ✅ Complete | Geometric DRC, Well proximity, Stress effect |
| | `so-em` | Electromigration (EM), IR Drop Signoff | ✅ Complete | Black's Equation, Dynamic Voltage Drop (DVD) |
| | `so-eco` | Engineering Change Orders (ECO) & Tapeout | ✅ Complete | Pre-mask vs Post-mask, Spare cells, OASIS/GDSII |
| **Track 6: Advanced Nodes** | `adv-finfet` | 3D FinFET & Gate-All-Around (GAA) | ✅ Complete | Nanosheets, MBCFET, Self-Heating Effect (SHE) |
| | `adv-euv` | Extreme Ultraviolet (EUV) & Lithography | ✅ Complete | 13.5nm EUV, High-NA (0.55 NA), SAQP, EPE |
| | `adv-chiplets` | 2.5D/3D Chiplets & Advanced Packaging | ✅ Complete | TSMC CoWoS, Intel EMIB, Hybrid Bonding, UCIe |

---

## 🛠️ Verification & Test Log

| Test Case | Method | Target Output | Status |
| :--- | :--- | :--- | :---: |
| **Syntax Check `app.js`** | `node -c app.js` | Exit code 0, 0 syntax errors | 🟢 PASS |
| **Local HTTP Server** | `http://localhost:8088` | HTTP 200, 106 KB payload | 🟢 PASS |
| **Workstation Ribbon** | DOM Query `.vlsi-workstation-bar` | Status pills, active indicators rendered | 🟢 PASS |
| **'LEARN' Academy Rendering** | DOM Query `#learnTrackTabs` | 6 Track buttons + "All Tracks" button | 🟢 PASS |
| **Lesson Search Filter** | Dynamic Query `#learnSearchInput` | Live search matches keywords across 24 lessons | 🟢 PASS |
| **Study Notes Modal** | DOM Query `#lessonModalBackdrop` | Opens on click, renders formulas & 3 Q&As | 🟢 PASS |
| **Lesson Progress Persistence** | `localStorage` inspection | Key `educatevlsi_studied_lessons` persists state | 🟢 PASS |
| **Silicon Study Vault Rendering** | DOM Query `#studyVaultGrid` | Renders 24 asset cards across 4 categories | 🟢 PASS |
| **Study Vault Category Tabs** | Click `.study-vault-filter-nav button` | Filters cards to Foundations, Phase2, LMS, Videos | 🟢 PASS |
| **Study Vault Search** | Input into `#studySearchInput` | Instant client-side filtering by keywords | 🟢 PASS |
| **12 Live Calculators Suite** | Event listener input triggers | Real-time calculation across all 12 engines | 🟢 PASS |
| **10-Point Debug Priority Card** | DOM Query `#debugPriorityCard` | 10 ordered triage steps with numbered badges | 🟢 PASS |
| **Flashcard 3D Interaction** | Keyboard (`Space`, `M`, arrows) | Flip animation, mastery counter updates | 🟢 PASS |
| **Checklist Persistence** | Checkbox click events | Key `educatevlsi_checklists` persists state | 🟢 PASS |
| **OpenGraph & Twitter SEO** | DOM Query `<meta property="og:...">` | All tags present with valid 1200x630 banner image | 🟢 PASS |
| **JSON-LD Schema.org** | JSON Parser `<script type="application/ld+json">` | Valid syntax for WebSite, WebApp & Course | 🟢 PASS |
| **Sitemap XML Validation** | XML Parser `sitemap.xml` | 14 URLs indexed with valid namespaces & dates | 🟢 PASS |
| **Robots.txt Crawl Directives** | File validation `robots.txt` | Disallow: none, Allow: /, Sitemap link valid | 🟢 PASS |
| **Git Remote Tracking** | `git status` on `main` | Branch up-to-date with `origin/main` | 🟢 PASS |
| **Firebase Edge CDN (Workstation)** | `https://educate-vlsi.web.app` | HTTP 200, 114 KB payload | 🟢 PASS |
| **Firebase Edge CDN (HTML Lab)** | `/study/day1_cmos_foundations.html` | HTTP 200, 68 KB payload | 🟢 PASS |
| **Firebase Edge CDN (PDF Manual)** | `/study/LMS_ICC_Lab_Manual.pdf` | HTTP 200, 5.3 MB payload | 🟢 PASS |
| **Silicon Studio GUI (5 Panels)** | Inverter, STA, MOSFET, Flow, Logic | Live SVG rendering, interactive sliders | 🟢 PASS |
| **Hero Tech Badges Non-Overlap** | DOM Query `.hero-tech-chips-bar` | Docked cleanly below banner, 0 overlap | 🟢 PASS |
| **Modal Study Drawer Opening** | Click `btn-open-lesson` / card | Smooth activation, backdrop scroll lock | 🟢 PASS |
| **Multi-Tab Learning Depth** | 25 lessons × 5 tabs (125 cycles) | Formulations, SI units, EDA recipes, Q&As | 🟢 PASS |

---

### Phase 6: Mobile Views UI/UX Overhaul, Silicon Interactive Studio GUI Lab & Deep Learning Expansion
- [x] **Mobile Views UI/UX Overhaul**:
  - Eliminated horizontal viewport scrolling on narrow mobile screens (< 380px) via `overflow-x: hidden`, `max-width: 100vw`, and fluid `clamp()` typography.
  - Implemented glassy backdrop overlay (`.mobile-nav-backdrop`) with `backdrop-filter: blur(12px)` and body scroll-locking (`body.nav-drawer-open`).
  - Redesigned the lesson study drawer on mobile into an app-native bottom sheet (94vh, top-rounded, touch-scrolling body, sticky header, full-width action buttons).
  - Overhauled all workstation grids (`.flashcards-grid`, `.calculators-grid`, `.debug-errors-grid`, `.learn-modules-grid`, `.study-vault-grid`) from rigid fixed sizes to fluid `minmax(min(100%, 320px), 1fr)`.
  - Re-organized `.floating-tech-chip chip-1` and `chip-2` from overlapping absolute positions over the channel banner into an organized, dedicated `.hero-tech-chips-bar` situated cleanly between the banner and the channel profile.
- [x] **Silicon Interactive Studio & GUI Lab (`#siliconStudioWrap`)**:
  - **CMOS Inverter VTC & Carrier Simulator**: Real-time analytical VTC curves ($V_{OH}, V_{OL}, V_{IH}, V_{IL}, V_M$), dynamic Noise Margins ($NM_H, NM_L$), and charge carrier drift visualization in NMOS/PMOS channels.
  - **STA Timing Slack & Waveform Lab**: 3-lane dynamic SVG timing waveforms (Launch Clock, Data at D-Pin, Capture Clock) with real-time Slack calculation ($\text{Slack} = T_{clk} - T_{skew} - T_{c2q} - T_{comb} - T_{setup} - T_{unc}$), dynamic setup hazard highlight zone, and live violation banner.
  - **MOSFET IV Physics & Channel Regime Simulator**: Family of $I_{DS}-V_{DS}$ characteristic curves across $V_{GS}$ bias steps, active operating point marker, dynamic regime badge (Cutoff, Linear, Saturation), and SVG physical channel pinch-off diagram.
  - **ASIC Physical Design 10-Stage Flow Explorer**: 10-stage sequential interactive pipeline stepper (Synthesis $\to$ Floorplan $\to$ Power Plan $\to$ Placement $\to$ CTS $\to$ Route $\to$ DRC/LVS $\to$ Parasitic Ext $\to$ STA Signoff $\to$ Tapeout) with live inputs/outputs, key EDA commands (Innovus/ICC2), and critical failure modes.
  - **Standard Cell Logic & Stick Layout Switcher**: 6-gate logic laboratory (INV, NAND2, NOR2, AND2, OR2, XOR2) with live dynamic truth table highlighting active input state, transistor switch state summary (ON/OFF), and colored SVG stick diagram layout.
- [x] **Deep Educational Expansion across all 25 Curriculum Lessons (`LESSON_EXPANDED_DATA`)**:
  - Resolved `btn-open-lesson` click activation and eliminated scope errors by hoisting `LESSON_GUI_MAP` to file scope and mapping all 25 lessons to the Silicon Studio.
  - Made the entire `.learn-module-card` clickable with `style="cursor: pointer;"` while isolating button clicks via `event.stopPropagation()`.
  - Enhanced the 5 modal study tabs with vast, foundry-validated technical information:
    - **`📖 Core Theory`**: Executive briefing, deep semiconductor physics, silicon architecture & EDA tool flow impact, and PPA design trade-offs.
    - **`📐 Formulas & Math`**: Monospace equation callouts, comprehensive term-by-term physical variable tables with SI engineering units, real-world worked numerical examples with calculations and signoff pass/fail judgments, and PVT corner sensitivity analyses.
    - **`⚡ Interactive GUI Lab`**: Direct launcher to corresponding Silicon Studio simulators with 3 guided engineering experiment challenges.
    - **`💡 PD Practitioner Tips`**: Foundry tapeout gotchas, production EDA TCL command recipes for Cadence Innovus and Synopsys ICC2/PrimeTime, and signoff verification checklists.
    - **`🎯 Interview Q&A`**: Tier-1 semiconductor company interview questions with difficulty tags, Core Engineering Insights, and deep-dive solutions.

---

### Phase 7: PD Mentorship Integration, Advanced Mathematics Display, Warm Theme & Ergonomic UX
- [x] **PD Mentorship Masterclass Series Integration**:
  - Ingested, modernized, and styled **Session 4 (`session4_synthesis_sdc.html`)**, **Session 5 (`session5_floorplanning.html`)**, and **Session 6 (`session6_power_planning.html`)** across both `D:\EducateVLSI\Study\` and `D:\EducateVLSI\WebPage\study\`.
  - Upgraded each document with a responsive sticky top portal navbar (EducateVLSI branding, instant Dark/Light theme switch, and return navigation).
  - Integrated inter-session sequential navigation footers (Next / Previous session buttons).
  - Added dedicated `PD Mentorship` category tab (`data-cat="mentorship"`, badge count 3) in `index.html` and registered all 3 sessions into `STUDY_VAULT_ITEMS` in `app.js`, expanding the Silicon Study Vault catalog from 24 to 27 comprehensive assets.
- [x] **Mobile Navigation Drawer Stacking & Toggle Fix**:
  - Identified and resolved z-index collision where `.navbar` (`z-index: 100`) was overridden by `.mobile-nav-backdrop.active` (`z-index: 998`), obscuring the navigation drawer.
  - Elevated `.navbar` to `z-index: 1000` (`z-index: 1005` on `body.nav-drawer-open`) and `.nav-menu` to `z-index: 1002` with high-opacity glassmorphism backdrop (`var(--bg-glass-heavy)`).
  - Wired animated CSS hamburger-to-close (`✕`) morph on `.mobile-toggle-btn.active`.
  - Ensured drawer auto-closes cleanly on backdrop click, nav link click, or Escape key press.
- [x] **Structured Mathematical Formula Callouts (`.lesson-formula-callout`)**:
  - Overhauled raw plain text boxes into publication-grade mathematical callout cards.
  - Implemented `.formula-header` bar with category badges (`VLSI Physical & Timing Formulation` / `Mathematical Derivation`) and SVG icons.
  - Built 1-click `Copy Formula` button with clipboard API integration and temporary `Copied!` confirmation.
  - Integrated KaTeX CDN support and authored `formatMathForDisplay()`, `enhanceFormulaCallouts()`, and `copyFormulaToClipboard()` utilities.
  - Implemented structured formula callouts across all 3 mentorship session files and the interactive lesson study modal.
- [x] **Floating Page Up & Page Down Viewport Controls**:
  - Embedded `#pageScrollControls` floating action button cluster (`#btnPageScrollUp` and `#btnPageScrollDown`) at the bottom-right of the viewport.
  - Styled with backdrop blur, subtle shadows, theme-adaptive styling, and hover tooltips.
  - Programmed smooth window scrolling (`window.scrollBy({ top: ±window.innerHeight * 0.82, behavior: 'smooth' })`).
  - Added global keyboard shortcut support for <kbd>PageUp</kbd> and <kbd>PageDown</kbd> keys (excluding active text inputs).
- [x] **Compact Mid-Page Sticky Navigation (`nav-container tiny` / `.navbar.scrolled`)**:
  - Engineered `.navbar.scrolled .nav-container` and `.nav-container.tiny` (52px height, compact logo, compact action chips) for mid-page navigation.
  - Added debounced scroll listener toggling compact classes at `window.scrollY > 60`.
  - Implemented real-time scrollspy to dynamically highlight the current active section link.
- [x] **Professional Premium Warm Light Theme**:
  - Re-engineered `[data-theme="light"]` variables for optimal reading comfort and contrast:
    - Base: Warm unbleached ivory paper (`--bg-core: #f8f5ee; --bg-primary: #fdfbf7;`).
    - Typography: High-contrast obsidian ink (`--text-primary: #18181b;`) and warm slate (`--text-secondary: #3f3e3a;`) for razor-sharp letter legibility.
    - Card Borders: Warm linen borders (`--border-medium: #d4cbbd;`).
    - Accents: Deep royal sapphire blue (`--accent-cyan: #0284c7;`) and warm amber (`--accent-amber: #b45309;`).
    - Background consistency: Replaced inline dark backgrounds with `var(--section-alt-bg: rgba(237, 230, 218, 0.65);)`.
    - Subtle drafting grid: Ambient grid overlay on light mode via `body::before`.
- [x] **Section Ending Margin Divider Lines**:
  - Added `.section-spacer::after` and `.hero-section::after` multi-stop gradient divider lines across section boundaries.
  - Added `.section-spacer::before` diamond jewel glyph (`\25C6`) resting on `var(--bg-core)` for clean visual separation.

---

### Phase 8: Firebase Auth, TCL Terminal Practice Lab, Security Hardening, Navigation Fixes & PWA Web App
- [x] **Interactive TCL Terminal Practice Lab (`#tcl-practice`)**:
  - Built a safe client-side TCL 8.6 interpreter (zero `eval()` / `new Function()`, loop & recursion guards) with a recursive-descent `expr` evaluator, core control flow, lists, strings, regex, dicts, arrays, and procedures.
  - Added mock Synopsys ICC2 / PrimeTime `top_riscv_core` design database (`13` cells, `2` SRAM macros, `11` nets, `9` ports) supporting `get_cells`, `get_nets`, `get_ports`, `sizeof_collection`, `foreach_in_collection`, `get_attribute`, `create_clock`, `report_timing`, `report_area`, `report_power`, and `check_design`.
  - Built Split / Terminal / Editor workspace tabs, `tclsh %` / `icc2_shell >` prompt switcher, command history, quick-insert chips, line-numbered script editor (`Ctrl+Enter`, `Tab`), per-account script persistence, `.tcl` export, and **8 guided validated challenges**.
  - Promoted **`TCL Lab`** (`#navLinkTclLabTop`) to a top-level navbar link with scrollspy highlight and implemented **viewport Fullscreen mode** (`#tclFullscreenBtn`, `#tclPaneFullscreenBtn`, `Escape` exit, iOS-safe CSS overlay).
- [x] **Firebase Authentication & Google Sign-In (`educate-vlsi`)**:
  - Registered official Firebase Web App (`1:362517903516:web:6a10e97824400935671559`) and integrated Firebase v10 compat SDK (`firebase-app-compat.js`, `firebase-auth-compat.js`).
  - Added **Continue with Google** (`signInWithPopup` + redirect fallback), **Email/Password Sign In & Sign Up**, **Forgot Password** reset email, Google profile photos, profile editing (`updateProfile`), progress JSON export, and `onAuthStateChanged` sync.
  - Fixed Auth modal CSS bug where `.auth-form { display: flex; }` overrode `[hidden]` (displaying both forms simultaneously). Removed demo account login and all legacy local-only password hashing helpers.
- [x] **Content Gating, PDF Protection & Odoo Cleanup**:
  - Gated non-preview chapters (`ece-pn`, `ece-mosfet` free preview), Study Vault items (`day-1` free preview), `#resources`, Silicon Studio, Flashcards, 12 Calculators, Debug Center, TCL Script Generator, TCL Practice Lab, Checklists, and ICC2 Terminal behind Sign In overlays and JS guards, plus a global capture-phase `.pdf` click interceptor.
  - Encrypted local copies of `LMS_ICC_Lab_Manual.pdf` (19 pp) and `LMS_PD_Notes.pdf` (138 pp) with **AES-256** (`pypdf`) and excluded both from online hosting via `firebase.json` `hosting.ignore`, `sitemap.xml`, Study Vault, and footer (verified `HTTP 404` online). Added `Cache-Control: no-cache, must-revalidate` for `**/*.pdf`.
  - Deleted `assets/docs/The_Odoo_Blueprint.pdf` and removed all Odoo cards and references across the site (verified `HTTP 404` online and zero references remaining).
- [x] **Navbar Ergonomics & Brand Header Fixes**:
  - Changed `body` from `overflow-x: hidden` to `overflow-x: clip` and pinned `.navbar.scrolled` with `position: fixed; top: 0` + `#navbarSpacer` + `html { scroll-padding-top: 68px; }` so the minimized `52px` nav container always remains visible on scroll with zero layout jump.
  - Fixed `.brand-title` wrapping (`Educate` above `VLSI`) with `flex-shrink: 0; white-space: nowrap;` and responsive `<= 1280px` spacing.
- [x] **Progressive Web App (PWA) Support**:
  - Generated square PNG app icons (`180`, `192`, `512`, `512-maskable`) under `assets/icons/`.
  - Added `manifest.json` (`standalone`, shortcuts) and `sw.js` (network-first shell caching with strict bypass for Firebase Auth, Google APIs, cross-origin CDNs, `.pdf`, and `.mp4`) plus `no-cache` headers in `firebase.json`.
  - Added slide-up **Install EducateVLSI App** banner (`#pwaInstallBanner`) for new visitors with native `beforeinstallprompt`, iOS Safari Add-to-Home-Screen guide, 7-day dismissal memory, and persistent footer install button.

---

## 🚀 Ongoing & Future Roadmap (Phase 9 Backlog)

The following items are planned for future iterations of the platform:

- [ ] **Interactive Waveform Visualizer**:
  - Add interactive SVG-based timing diagram generator illustrating setup/hold violation windows and clock jitter dynamically.
- [ ] **SDC Syntax Checker / Linter**:
  - Web-based text area to paste timing constraints and check against standard SDC syntax with instant error highlighting.
- [ ] **Interactive LEF/DEF 2D Canvas Viewer**:
  - Lightweight canvas component allowing users to load and visualize basic standard cell and macro pin placement coordinates.
- [ ] **Exportable Study Certificates**:
  - Generate a downloadable SVG/PDF "Physical Design Foundations Certificate" upon completing all 24 modules, 24 study labs, and 74 flashcards.
- [x] **Offline PWA Support**:
  - Added `manifest.json`, PNG app icons, Service Worker (`sw.js`), and install notification banner for desktop and mobile.
- [ ] **Cloud Firestore Cross-Device Sync**:
  - Sync lesson completion, flashcard mastery, checklists, TCL challenge progress, and saved scripts to Firestore keyed by Firebase Auth `uid`.
- [ ] **Firebase Storage + Cloud Functions for Protected PDFs**:
  - Serve gated/PIN-protected manuals server-side with rate-limited verification and expiring signed URLs.

---

## 👥 Contributors & Contact

- **Lead Engineer & Instructor**: EducateVLSI Team
- **Official YouTube**: [@EducateVLSI](https://www.youtube.com/@EducateVLSI)
- **Primary Repository Workspace**: `D:\EducateVLSI\WebPage`
- **GitHub Repository**: [github.com/Vishnu-000/EducateVLSI](https://github.com/Vishnu-000/EducateVLSI)
