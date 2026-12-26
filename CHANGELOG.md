# DW ANTENNA — Changelog

## [2.3 Official] — 2026-12-26

### New Features
- **52 Verified Antennas (+13 New Classic Builds)**: Added **Delta Loop Beam (3-El & 5-El)**, **Cubical Quad Beam (3-El & 4-El)**, **HB9CV (2-El Phased)**, **Tape Measure 2m Yagi (3-El)**, **Flower Pot (Coax Vertical)**, **Super J-Pole (Collinear)**, **ADS-B 1090 MHz Spider**, **QFH Weather Sat (137 MHz)**, **Inverted-L (160/80/40m)**, **Half-Wave Sloper**, and **Carolina Windom (4:1)** — all with vector Build Wizard preview icons and shop blueprint schematics.
- **Self-Contained HTML Manuals With Embedded Blueprints**: Both **`BUILD WIZARD` → `SAVE PRINTABLE HTML MANUAL`** and **`DOCTOR` → `SAVE PRINT MANUAL`** now embed the full black-ink shop blueprint PNG directly inside the HTML (base64 data URI — print, hit the hardware store, build, done!).

### Fixed & Audited
- **All 6 Raw-Impedance SWR Bugs Fixed** (`52/52` headless smoke test, `0` unexpected flags): `DeltaLoop` (`¼λ 75Ω` stub → **`1.07:1`**), `QuadLoop` (**`1.11:1`**), `Skyloop` (**`1.07:1`**), `FoldedDipole` (`4:1` → **`1.45:1`**), `OcfWindom` (`4:1` → **`1.05:1`**), `Beverage` (`9:1` → **`1.04:1`**).
- **Blueprint Schematics & Labels**: Fixed `TapeMeasureYagi` and `Hb9cv` schematic drawings, nudged `DeltaLoop` side labels clear of diagonal wires, fixed `(1Λ)` → `(1λ)`, and updated all headers/footers dynamically to **`2.3`**.
- **Full XAML Color/Theme Audit**: `17/17` ComboBoxes dark-themed, `0` hardcoded white/black mismatches, all `YagiWizardWindow` buttons styled with `GoldButton` / `SteelButton` (clean `0.42` disabled state), and all stale `1.0`/`2.0` UI version strings updated to **`2.3`**.

---

## [2.2 Official] — 2026-12-26

### New Features
- **Enhanced `STACK` Tab — Live Polar Plot, `+3/+6 dB` Check, Back-Door Warning, Lobe & Polarization Guide**:
  - **Live `StackPlotControl` polar plot** comparing single Yagi (dashed) vs combined 2-bay / 4-bay array pattern (solid gold) using the exact in-phase array factor.
  - Tells you immediately whether you hit **`+3 dB`** (2 bays) / **`+6 dB`** (4 bays) or fell short.
  - Warns about **mutual coupling (`< 0.50 λ`)** and **grating lobes / opening the back door (`> 1.25 λ`)**.
  - Explains **lobe shape** for vertical vs horizontal stacks, **2 horizontally polarized Yagis** (side-by-side tip-to-tip vs stacked vertically), feed tips (`100 Ω` parallel → `50 Ω`), and **11m CB / 2m / 440** spacing cheat sheet.
- **One-Button Default Optimize (`Gain with a clean back`)**: First click on **`3 · OPTIMISE`** now optimizes **Gain + Front-to-Back + `1.00:1` SWR** together — no need to run it twice.
- **Comma-to-Period Input Warning**: Warns and auto-fixes accidental commas in numbers (e.g., `27,025` → `27.025`) in both the main window and `YAGI WIZARD`.
- **Boom Length & Export Guide** added inside **`YAGI WIZARD` Step 5** and the built-in **`MANUAL`** tab.

### Fixed
- **Full Screen Layout Overhaul (Screenshot-Verified)**: Moved presets/wizards to Row 0 right, switched Row 1 to a `WrapPanel`, switched all **15 right-side tabs** to a **2-row `WrapPanel`**, widened canvas to `1600 × 960` (`360` / `*` / `460`), and centered the window cleanly inside `WorkAreaDip()`.
- **Dark-Themed Dropdowns & Disabled Buttons**: Added an implicit `ComboBoxItem` style, `IsSelected` highlight, explicit selection text foreground, `StaysOpen="False"`, and disabled button opacity (`0.42`) across **all 17 dropdowns** and the **`YAGI WIZARD`**.
- **Removed Duplicate Optimizer Button**: Collapsed the redundant `RUN OPTIMISE` button on the `OPTIMISE` tab so only **`3 · OPTIMISE`** (left panel) triggers optimization.

---

## [2.1 Official] — 2026-12-26

### New Features
- **5-Step `YAGI WIZARD` (top bar)**: Guided step-by-step designer walking users from **1 · Band & `Z0` → 2 · Build Baseline → 3 · Resonate (`X ≈ 0`) → 4 · Optimise & Auto Match (`→ 1.00 SWR`) → 5 · Apply to Main Design**.
- **One-Click Optimize Pipeline**: Clicking **`3 · OPTIMISE`** or **`RUN OPTIMISE`** automatically runs **`Resonate` → `Optimize pattern` → `Auto-Match → 1.00:1 SWR`** in one click, shows true original → final numbers, and refreshes every plot immediately.
- **Plain-English Match Recommendations (`DiagnoseMatch`)**: Whenever SWR stops above `1.05:1`, the `OPTIMISE` box, status bar, and `YAGI WIZARD` explain exactly what to change (radiator too long/short, low/high `R`, Hairpin/Gamma, `12.5 Ω` folded dipole, or `75 Ω / 100 Ω`).
- **New Target `Z0` Presets**: Added **`12.5 Ω (Folded Dipole → 50 Ω)`**, **`25 Ω (Hairpin / 2:1)`**, and **`100 Ω (Stack 2 → 50 Ω)`** alongside `50 Ω` and `75 Ω`, with exact `:0.#` decimal formatting.
- **Full Windows Narrator / UI Automation Accessibility (`AccessibilityHelper.cs`)**: Spoken names, help text, clean `Tab` stops, and polite live-region announcements across all 6 windows for blind/low-vision users.
- **Voice Board-Style DPI-Aware Screen Scaling (`WorkAreaDip()`)**: Reads physical work area ÷ DPI scale, clamps to 95%, and keeps all corners on-screen across 1080p, 1440p, 4K, and 125%/150% displays.
- **Numbered Workflow & Helper Strip**: Renamed `START` → **`RUN OPTIMISE`**, numbered **`2 · RESONATE` → `3 · OPTIMISE` → `4 · AUTO MATCH`**, and added a **`NEXT STEP`** helper strip + step tooltips.
- **Auto-Update Check (Windows + Android)**: Checks GitHub Releases automatically on startup, plus **`F9`** on Windows and **`CHECK FOR UPDATES`** on Android.

### Fixed
- **Strict SWR Guard**: `4 · AUTO MATCH` enforces `MaxSwr = StartSwr` (can never raise SWR) and unlocks all elements including the driven element. Non-SWR goals cap at `Math.Max(1.25, StartSwr)` (removed the `+0.15` slack). Verified `1.00:1` SWR across `12.5 Ω`, `50 Ω`, and `100 Ω` in headless smoke tests.
- **Smith Chart Sweep Curve Bug**: Fixed `BandSweep` not populating `_shown.Sweep*`, so Smith Chart previously showed `Swept points: 0`.
- **Full US / Metric Unit Parity**: Fixed Gamma Match inputs/labels, Element Taper inputs/defaults/output, telescopic weight (`lb`/`kg`), BOM boom OD, Build Doctor diagnostics/exports, Build Sheet PDF notes/mass, `Summary` / `TxtHint`, and `AllAntennas` formatting.

---

## [2.0 Official — Auto Match & US Units Update] — 2026-12-26

### Fixed & Improved
- **`AUTO MATCH` targets 1.0:1 SWR directly**: Reduced the gain tie-breaker weight inside `OptimizeGoal.Swr` from `0.2` to `0.005` so matching prioritizes hitting `1.0:1` SWR first.
- **Tighter SWR guard on non-SWR goals**: Lowered default `MaxSwr` floor and `TightBack` penalty threshold from `1.5:1` to `1.25:1` (still allowing `StartSwr + 0.15` slack) so optimizing for Gain, F/B, or Tight Back won't ruin the feed match.
- **Clearer optimizer readouts & in-app guide**:
  - Added `(before → after)` labeling to both optimizer readouts so `SWR 1.45 → 1.05` is never mistaken for a range.
  - Added a **HOW AUTO MATCH & OPTIMISE WORK** box right inside the `OPTIMISE` tab, updated the left-panel `OPTIMISE` button tooltip, and added a matching **AUTO MATCH & OPTIMISE GUIDE** section to the built-in `MANUAL` tab.
- **Auto-Update Check (Windows + Android)**: Checks GitHub Releases (`davew41-beep/dw-antenna`) automatically at startup—just like **DW Voice Board**. Press **`F9`** anytime on Windows (or tap **`CHECK FOR UPDATES`** on Android) to check manually.
- **Full US (`INCHES / FT`) ↔ Metric (`mm / m`) unit parity across every screen & export**:
  - Fixed **Gamma Match** input labels (`ROD DIA`, `SPACING`) and live unit conversion/parsing.
  - Fixed **Element Taper** input defaults (`0.625`, `0.500`, `0.375` in), labels, unit conversion, and `Effective OD` / `Electrical correction` output.
  - Fixed telescopic summary weight (`lb`/`kg`), **BOM** boom tubing OD (`in`/`mm`), **Build Doctor** diagnostics & weight/turning radius, **Build Sheet PDF** notes/mass column, **Blueprint / Shop Drawing PNG**, **HTML manual**, and **AllAntennas** length formatting to strictly follow the selected unit system with no leftover metric parentheticals in US mode.

---

## [1.0 Official] — 2026-12-25

First official retail-ready release of **DW ANTENNA** — a complete, self-contained Windows x64 Yagi-Uda antenna designer, optimizer, RF analyzer, structural calculator, and CAD blueprint generator.

---

### Major Features — Complete 14-Tab Suite

#### Live Solver & Geometry (`RESULT`, `BAND`, `COAX`, `TABLE`, `STACK`, `OPTIMISE`)
- **Real-time induced-EMF (mutual impedance) Yagi solver** recalculating gain (`dBi` / `dBd`), front-to-back ratio, feed impedance (`R + jX`), SWR, and E/H polar radiation patterns instantly as you type, drag, or scroll.
- **Interactive boom editor**: Drag any element to change spacing; scroll the mouse wheel over an element to adjust length. Every analytical tab updates live.
- **Built-in DL6WU & OWA presets**: `11m CB 1.8λ`, `11m CB 1.2λ`, **`11m CB 0.9λ OWA`** (wideband 50 Ω direct-feed style), **`11m CB 0.45λ (2-el)`**, `10m`, `6m`, `2m`, `70cm`, and `23cm`.
- **Band Sweep (`BAND`) & Numerical Table (`TABLE`)**: Full frequency sweep plots with drag-to-zoom and right-click reset, plus resistance/reactance chart.
- **Multi-Bay Stacking (`STACK`)**: Stacking spacing, capture area, and stacking gain calculator.
- **Auto Optimizer (`OPTIMISE`)**: Live coordinate-search optimizer with target goal selection, progress readout, and early cancel.
- **Coax Calculator (`COAX`)**: Matched loss, SWR mismatch loss, and actual watts reaching the antenna.

#### Feed Matching (`MATCH`) — Fixed & Expanded
- **Hairpin (Beta) Match** upgraded to exact **K6STI `YO` / ARRL Antenna Book** L-network equations:
  - Correctly checks `R >= Z0` and warns clearly that a hairpin can only **step UP** a lower feed resistance (recommending direct feed + 1:1 choke or Gamma Match when `R >= Z0`).
  - Expanded capacitive-branch trim sweep (`0.30 λ` floor) for reliable convergence.
  - Displays trimmed driven-element length, **`Q`**, target capacitive **`Xs`**, required shunt **`Xp`**, exact inductance **`L` (nH)**, physical stub length (`in`/`mm`/`λ`), post-match SWR, and shorting-bar tuning direction.
- **Gamma Match (Grounded Boom)** calculator added:
  - Computes rod diameter & spacing (automatic defaults if `0`), step-up ratio, asymmetric line `Z`, tap/rod length, series capacitor (`pF`), and approximate **RG-213/RG-8 coax-sleeve length** with tuning tip.
- **Plain-English Feed Advisor** (`READ THE FEED`).

#### Ground Reflections & Takeoff Angle (`GROUND`) — *New*
- Real **Fresnel two-ray ground reflection** engine (`εr` and `σ`) with presets for **Average**, **Very Good / Rich Soil**, **Poor / Rocky**, **Salt Water**, and **Perfect Ground**.
- Supports **Horizontal** and **Vertical** polarization at any height above ground.
- Crisp vector elevation polar plot (`0°` horizon → `90°` zenith) comparing **free space** (dashed) vs **ground-reflected lobes** (solid cyan), with peak **gain (dBi)**, **takeoff angle (°)**, **ground bonus (dB)**, and **3 dB elevation beamwidth**.

#### Live Vector Smith Chart (`SMITH`) — *New*
- Constant-resistance (`r = 0.2, 0.5, 1, 2, 5`) and constant-reactance (`x = ±0.2, ±0.5, ±1, ±2, ±5`) grid circles.
- **SWR 1.5:1** (dashed green) and **SWR 2.0:1** (dotted amber) rings.
- Live complex `Γ` impedance sweep curve, glowing gold dot at the design frequency, and count of swept points ≤ 1.5:1 / ≤ 2.0:1 SWR.

#### Balun, Choke & Boom Correction (`BALUN`) — *New*
- **4:1 Half-Wave Coax Balun** cut length & `¼λ` stub from coax velocity factor (`0.66` solid PE, `0.78–0.84` foam, `0.695` PTFE).
- **1:1 Air-Wound "Ugly" Coax Choke** turns, form diameter, and total coax length by band.
- **VK5DJ-style Boom-Correction Cut Table** showing `ELEM | POS | RAW | CORR | FINAL CUT` side by side.

#### Build Doctor, K7MEM Gain Builder & Blueprint Suite (`DOCTOR`) — *New*
- **K7MEM Quick Target-Gain Designer**: Enter target gain in **`dBd`** (`11.8–21.6 dBd`) to auto-size boom length (`2.2–39 λ`), generate the full DL6WU design in 1 click, show **`dBd` + `dBi`**, and estimate the ±3.5% (**7%**) usable bandwidth window.
- **Auto-Analyze / Find Errors**: Scans for missing/duplicate driven elements, tube collisions/tight spacing, unusual element lengths vs `λ`, thin-boom sag risks, high SWR, and low F/B ratio (`[OK]` / `[WARN]` / `[ERR]`).
- **6061-T6 Aluminum Weight vs Wall Thickness**: Dropdowns for element & boom wall thickness (`0.035"`–`0.125"`), exact Elements/Boom/Hardware/Total weight (`lb` & `kg`), and **RF skin depth (µm)** proof explaining why wall thickness affects strength/weight rather than gain or SWR.
- **Turning Radius & Wind Load** (from `dx-antennas.com/yagis/`): Turning radius (`ft` & `m`), projected cylindrical wind-load area (`sq ft`), and wind thrust (`lbs`) at **70 mph** & **90 mph**.
- **Coax Loss Comparison Table**: Ranks **RG-58**, **RG-8X**, **RG-213/RG-8**, **LMR-240**, **LMR-400**, **LMR-600**, and **7/8" Heliax** at your frequency, run length, and actual SWR.
- **Feedpoint & Tube Cross-Points**: Exact `90°` boom drill marks, cut lengths, half-element lengths, and `[FEED]` indicator.
- **White Shop Fabrication Blueprint PNG (`SHOP DRAWING PNG`)**: 1800×1220 black-ink engineering print with vertical element lengths, inter-element spacings, **true CG mast clamp**, coax routing + **`3–5° down` drip loop**, zoomed **`GAMMA DETAILS`** inset (square boom, SO-239, inner coax sleeve, aluminum gamma tube, clamp & spacing), and **`SPECIFICATIONS`** block.
- **Dark CAD Blueprint PNG (`SAVE PNG BLUEPRINT`)**: 1800×1200 navy CAD overview with scaled top-down drawing, cut list, weight, coax picks, and Build Doctor checks.
- **Printable HTML Build Manual (`SAVE PRINT MANUAL`)**: Print-ready browser manual (`Ctrl+P`).

#### Interactive 3D Pattern (`3D`) — *New*
- Pure WPF click-and-drag **3D Radiation Pattern Viewer** (double-click to reset orbit), color-graded from blue (nulls) → cyan (mid) → gold (main forward lobe).

#### Structural, Shopping List (BOM) & Taper (`SHOP`) — *New*
- **True Center-of-Gravity (CG) Mast Balance Point** weighted by boom, elements, clamps, and feed box (also drives the mast clamp position in the Shop Drawing PNG).
- **Static 6061-T6 Boom Sag** (Young's modulus `68.9 GPa`, hollow-tube inertia) + automatic **Overhead Truss Calculator** (kingpost height & front/rear guy-wire lengths when sag > `0.5"` or boom > `14 ft`).
- **Hardware Store Bill of Materials (BOM)**: Greedy bin-packer for **6 ft / 12 ft** aluminum stock sticks to buy (minimizing scrap %), plus clamps, vinyl end caps, stainless bolts, and SO-239 count.
- **3-Section Telescoping Taper Calculator**: `Center → Mid → Tip` OD effective diameter and electrical cut correction.

#### Built-in User Manual (`MANUAL`) — *New*
- Full in-app Quick Start, 14-tab guide, blueprint/export overview, and bench tuning tips right inside the app.

---

### UI, Units & Quality Fixes
- **Prominent US / EU Units Toggle**: Top-bar **`UNITS: [ INCHES / FT ]  [ METRIC (mm / m) ]`** instantly switches every live tab, PDF, PNG blueprint, and manual.
- **Unobstructed 2-Row Header**: Fixed overlap where buttons hid the title; removed all leftover `"Blue GOOPIS antenna"` / `"BETA 0.x"` evaluation text across `MainWindow.xaml`, `SplashWindow.xaml`, `App.xaml.cs`, and `BuildSheet.cs`.
- **Cross-Check Exports**: Added **MMANA-GAL (`.maa`)** export (`EXPORT MAA`) right beside **NEC-2 (`.nec`)** (`EXPORT NEC`) and multi-page **PDF Build Sheet** (`MAKE PDF`).
- **36 C# Format-String Bugs Fixed**: Replaced invalid `:0.1` / `:0.2` format specifiers (which printed literal `1`/`2` digits) with proper `:0.0` / `:0.00` across `MainWindow.xaml.cs`, `GroundPlotControl.cs`, `Radiation3DControl.cs`, and `BuildDoctor.cs`.
- **Verified**: `0` build warnings, `0` errors (`-warnaserror`), **`60/60` XAML event handlers verified**, **`61/61` headless math checks passed** across `11m CB`, `11m OWA`, `10m`, `6m`, `2m`, and `70cm`, and live launch/clean-exit smoke test passed.
