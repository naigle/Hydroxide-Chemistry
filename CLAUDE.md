# Hydroxide Chemistry Dashboard

Single-file interactive HTML dashboard: index.html
- LiOH / NaOH / KOH toggles, 12 charts, 0-400°C, 1-230 bar
- All physics in vanilla JS: no build step, Chart.js from cdnjs

## Critical model notes
- Psat(T): IAPWS-IF97 result is in MPa — multiply by 10 for bar (NOT 220.64)
- wRho: pressure correction from Psat(T), not from 1 bar
- wRho blend zone 320-374°C: IAPWS→PR to handle near-critical accurately
- pKw: Marshall-Franck formula returns log10(Kw) — must negate for pKw

## PDFs
- KOH_High_Temperature_Chemistry_Report.pdf — full technical report
- KOH_References_and_Formulas.pdf — all 21 refs + 10 formula sets
