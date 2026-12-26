# Changelog — DW ANTENNA

## v2.0 Official (2026-12-26)
- **NEW "WHAT DO YOU WANT TO BUILD?" Guided Builder Wizard** — auto-opens after the splash screen (cancel anytime with `I KNOW WHAT I WANT →`, `CLOSE`, `Esc`, or `X`), featuring a custom **antenna + wizard hat icon**.
- **41 complete guided build cards** with plain-English purpose filters, **"What's in my garage?"** quick-picker (*Coat hangers, Spare coax + SO-239, Scrap wire, Copper pipe, Aluminum tubing*), live vector diagrams, difficulty, estimated build time, parts cost, and space needed.
- **11-step walkthrough** from plain-English theory & CB 40-channel picker through **tape-measure fractions (nearest `1/16"`)**, spare coax cut check, parts/tools/substitutions, numbered build steps, **turn-by-turn balun/choke builder**, feedpoint, **NEC Article 810/820 grounding & safety**, color SWR strip + troubleshooting table, and **printable HTML manual with pencil checkboxes (`☐`)**.
- **39 verified antenna models (`ALL-ANT` tab):** Added Double Bazooka, Magnetic Loop (STL), Coat Hanger 2m Vertical, PDL-2 Style (2-El Quad), Moonraker 4 Style Beam, Discone (Scanner/SDR), FM/AM/SWL Dipole, Hy-Gain Penetrator 500, Sirio Gain-Master Style, Avanti Sigma 4 / Vector 4000, Cobweb (G3TXQ 5-Band), and Rybakov 806 (Portable) alongside all 27 horizontal/vertical/loop/wire/CB designs.
- **Custom white black-ink Shop Blueprint PNGs** for every antenna type (including PDL-2, Moonraker 4, Discone, FM Dipole, Double Bazooka, Magnetic Loop, Coat Hanger 2m).
- **Verified Research Fixes:**
  - Re-calibrated coax loss curves (`RfTools.CoaxDb`) directly to **Times Microwave / Belden datasheets** (e.g. `LMR-400`: `0.68 dB @ 30 MHz` / `1.53 dB @ 150 MHz`).
  - Updated `1:1` HF choke guidance per **Jim Brown (K9YC)** to **Fair-Rite Mix 31 (`FT240-31`)**.
  - Clarified **NEC Article 810/820** grounding (`#10 AWG` arrestor lead, `#6 AWG` ground-rod bonding).
- **Credits & Help:** Added **`SOURCES`** popup and full **Dave White · W3VAD & John Bartal · KC6MFX (Motormouth Maul)** author/contact block in the `MANUAL` tab.
- **Verification:** `MathAudit` **851 passed, 0 failed** · `dotnet publish -warnaserror` **0 warnings, 0 errors**.

## v1.0 Official (2026-12-25)
- Full 14-tab live Yagi-Uda designer, Hairpin & Gamma match, Fresnel ground takeoff, vector Smith chart, 3D radiation lobe, Build Doctor, Shop CG/sag/truss/BOM, Shop Blueprint PNG, PDF build sheet, NEC-2 & MMANA-GAL export, US/Metric toggle, and Venmo `@Davew41` splash screen.
