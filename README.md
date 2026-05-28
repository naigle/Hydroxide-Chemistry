# Hydroxide Chemistry

Interactive dashboard and technical documentation for LiOH, NaOH and KOH aqueous solution behaviour across 0–400 °C and 1–230 bar.

## Contents

| File | Description |
|------|-------------|
| `index.html` | Interactive dashboard — open in any browser |
| `KOH_High_Temperature_Chemistry_Report.pdf` | Full technical report |
| `KOH_References_and_Formulas.pdf` | All references and equations |

## Dashboard

Open `index.html` locally — no server or build step required. Chart.js is loaded from cdnjs.

### Inputs
| Slider | Range |
|--------|-------|
| Temperature | 0 – 400 °C |
| Pressure | 1 – 230 bar |
| Concentration | 0.1 – 12 M |
| Supersaturation factor | 1.1 – 10× |

Toggle LiOH / NaOH / KOH independently. All 12 charts update simultaneously.

### Charts
**Thermodynamics** — pH, pKw, water density, solubility  
**Electrochemistry** — E_cell vs T, E_cell vs P, HER/OER potentials, H₂/O₂ dissolved gas  
**Bubble dynamics** — detachment diameter vs T, detachment diameter vs P, nucleation radius, surface tension

## Physical models

| Quantity | Model |
|----------|-------|
| pKw | Marshall & Franck (1981) — density-based, valid 0–1000 °C / 1–10 000 bar |
| Water density | IAPWS-95 sat-liquid table + isothermal compression; Peng-Robinson EOS for supercritical |
| Saturation pressure | IAPWS-IF97 (Wagner et al. 2000) |
| Activity coefficients | Davies equation |
| Standard cell potential | LeRoy et al. (1980) |
| Bubble detachment | Fritz (1935) correlation |
| Surface tension | Weissenborn & Pugh (1996) |
| Gas density | Peng-Robinson EOS |
| Gas solubility | Henry's law + van't Hoff + Sechenov salting-out |

## Notes

- Above 300 °C, KOH and NaOH solubility data are sparse — values are extrapolated.
- Above 374 °C / 220.6 bar (critical point), water enters the supercritical regime. pKw uncertainty increases to ±0.5–1 unit. KOH solubility drops sharply as the dielectric constant collapses.
- Electrochemical potentials are thermodynamic equilibrium values only — overpotentials not included.
