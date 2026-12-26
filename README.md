# 📡 DW ANTENNA 2.3 Official

> **The All-in-One Windows Yagi-Uda Designer, RF Analyzer, 3D Pattern Viewer, Structural Calculator & CAD Shop Blueprint Generator.**  
> **Zero cloud. Zero subscriptions. Zero ads. Zero bloat.** Just one self-contained app that replaces **5 separate antenna tools**.

[![Download Latest Release](https://img.shields.io/badge/Download-v2.3%20Official%20(Windows%20x64)-gold?style=for-the-badge)](https://github.com/davew41-beep/dw-antenna/releases/tag/v2.3.0)
[![Donate on Venmo](https://img.shields.io/badge/Donate-Venmo%20%40Davew41-3D95CE?style=for-the-badge&logo=venmo&logoColor=white)](https://account.venmo.com/u/Davew41)

> **💚 Free to use — Donationware!**  
> If **DW ANTENNA** saves you hours of math or helps you build a killer Yagi, please consider tipping on Venmo to help support future updates:  
> **Venmo: [@Davew41](https://account.venmo.com/u/Davew41)**

![DW ANTENNA 1.0 Official — Live Yagi Designer](screenshots/result.png)

---

## 🔥 Why DW ANTENNA 1.0?

For decades, building a serious Yagi meant bouncing between **5 different programs** — one for RF math, one for ground gain, one for boom sag & weights, one for baluns, and pencil-and-paper for shop drill marks.

**DW ANTENNA 1.0 Official puts ALL of it on one live screen.**  
Drag an element on the boom or roll the mouse wheel over it, and **every single tab recalculates instantly.**

| Feature | 4nec2 | MMANA-GAL | VK5DJ | K7MEM | Yagi Mech | **DW ANTENNA 1.0** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Live Drag-and-Drop Boom Editor | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Real-Time Gain / F/B / R+jX / SWR | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ✅ |
| **K6STI YO / ARRL Hairpin (Beta) Match** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Gamma Match (Rod + pF + Coax Sleeve)** | ❌ | ❌ | ⚠️ | ❌ | ❌ | ✅ |
| **Fresnel Ground Takeoff Angle** | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **Live Vector Smith Chart** | ✅ | ⚠️ | ❌ | ❌ | ❌ | ✅ |
| **Interactive 3D Radiation Pattern** | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **4:1 Balun & 1:1 Ugly Choke** | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| **K7MEM Target-Gain (dBd) Auto Builder** | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Boom CG, Static Sag & Truss Calc** | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **6 ft / 12 ft Hardware Store BOM** | ❌ | ❌ | ❌ | ❌ | ⚠️ | ✅ |
| **Weight vs Wall Thickness & Skin Depth** | ❌ | ❌ | ❌ | ❌ | ⚠️ | ✅ |
| **Wind Load (70/90 mph) & Turning Radius** | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **White Black-Ink Shop Blueprint PNG** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Multi-Page PDF + Printable Manual** | ❌ | ❌ | ⚠️ | ❌ | ❌ | ✅ |
| **US (`INCHES / FT`) ↔ EU (`METRIC mm/m`)** | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ | **1-Click Top Bar** |
| **NEC-2 (`.nec`) & MMANA-GAL (`.maa`) Export** | ✅ | ✅ | ⚠️ | ❌ | ❌ | ✅ |

---

## 🛠️ Complete 14-Tab Suite

- **`RESULT`** — Live gain (`dBi` & `dBd`), front-to-back ratio, feed impedance (`R + jX`), SWR, 2D E/H polar patterns, and live band sweep.
- **`MATCH`** — **K6STI YO / ARRL Hairpin (Beta) Match** (`Q`, `Xs`, `Xp`, `L nH`, stub length, post-match SWR & shorting-bar guide), **Gamma Match** (grounded boom, rod/spacing, `pF` cap, coax sleeve), and plain-English **Feed Advisor**.
- **`STACK`** — Multi-bay stacking spacing, capture area, and stacking gain.
- **`OPTIMISE`** — Live coordinate-search optimizer with goal selection, early cancel, and built-in **How Auto Match & Optimise Work** guide. `AUTO MATCH` targets **1.0:1 SWR** (locking the currently selected element), non-SWR goals guard SWR at **1.25:1** max (or starting SWR + 0.15), and all results read **`before → after`**.
- **`BAND`** — SWR, gain & F/B plots with drag-to-zoom and right-click reset.
- **`COAX`** — Matched loss, SWR mismatch loss, and actual watts reaching the antenna.
- **`TABLE`** — Exact band-sweep numbers plus feed resistance/reactance chart.
- **`GROUND`** — Fresnel two-ray ground reflections (`Average`, `Very Good`, `Poor/Rocky`, `Salt Water`, `Perfect`), Horizontal/Vertical polarization, takeoff angle (`°`), and ground gain bonus.
- **`SMITH`** — Live vector Smith Chart with `SWR 1.5:1` / `2.0:1` rings and design-frequency gold dot.
- **`BALUN`** — 4:1 half-wave coax balun cut length, 1:1 air-wound ugly choke turns/form by band, and **VK5DJ-style boom-correction cut table**.
- **`DOCTOR`** — **K7MEM Target-Gain (`dBd`)** auto-builder, auto error analyzer (`[OK]` / `[WARN]` / `[ERR]`), 6061-T6 weight vs wall thickness + RF skin depth proof, wind load (70/90 mph), turning radius, coax loss comparison table, cross-point drill marks, **Shop Drawing PNG**, **CAD PNG Blueprint**, and **Printable HTML Manual**.
- **`3D`** — Click-and-drag interactive 3D radiation lobe (double-click to reset).
- **`SHOP`** — True **Center-of-Gravity (CG)** mast balance point, static 6061-T6 boom sag, overhead truss calculator, **6 ft / 12 ft aluminum stock BOM** (minimizing scrap), and **3-section telescoping taper calculator**.
- **`MANUAL`** — Full built-in user manual right inside the app!

---

## 🖼️ Print-Ready Shop Blueprint Output

Click **`DOCTOR` → `SHOP DRAWING PNG`** to generate a razor-sharp **1800×1220 white black-ink engineering blueprint** ready for your workbench printer:
- Vertical element cut lengths right above every tip
- Inter-element center-to-center spacings between every element
- **True CG mast clamp position** (weighted by boom, elements, clamps & feed box)
- Coax feedline routing with **`3–5° down` drip loop**
- Zoomed **`GAMMA DETAILS`** inset (square boom, SO-239, inner coax sleeve, aluminum gamma tube, clamp & spacing)
- Complete **`SPECIFICATIONS`** block

![DW ANTENNA Shop Fabrication Blueprint](screenshots/shop_drawing_sample.png)

---

## 📸 Screenshots

| Ground Reflections & Takeoff Angle | Live Vector Smith Chart |
|---|---|
| ![Ground Takeoff](screenshots/ground.png) | ![Smith Chart](screenshots/smith.png) |

| Match (Hairpin + Gamma + Feed Advice) | Balun, Choke & Boom Correction |
|---|---|
| ![Match Tab](screenshots/match.png) | ![Balun Tab](screenshots/balun.png) |

| Build Doctor & Blueprint Suite | Interactive 3D Radiation Pattern |
|---|---|
| ![Build Doctor](screenshots/doctor.png) | ![3D Pattern](screenshots/3d.png) |

| Shop Balance, Sag, Truss & BOM | Built-in User Manual |
|---|---|
| ![Shop Tab](screenshots/shop.png) | ![User Manual](screenshots/manual.png) |

| Band Sweep | Coax Calculator |
|---|---|
| ![Band Sweep](screenshots/band.png) | ![Coax Calculator](screenshots/coax.png) |

---

## ⬇️ Download (Windows 10 / 11 x64 & Android)

Head to the **[Releases page](https://github.com/davew41-beep/dw-antenna/releases/tag/v2.3.0)**:
- **`DW-ANTENNA-2.3-Official-win-x64.zip`** — Windows installer (`DW_ANTENNA_Setup.exe`). Checks GitHub automatically on startup; press **`F9`** anytime for a manual update check.
- **`DW-ANTENNA-2.3-Official.apk`** — Signed Android APK. Checks GitHub automatically on startup or via **`CHECK FOR UPDATES`**.

> *Binary release only — no source code is hosted in this repository.*

Full release notes: [CHANGELOG.md](CHANGELOG.md)
