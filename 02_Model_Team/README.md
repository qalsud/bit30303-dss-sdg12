# 02 — Spreadsheet / Decision Model Team

**Team members:** MUHAMMAD HAIQAL BIN SUDERMAN (DI240056) · MUHAMMAD DANIAL BIN SHAHARUDDIN (DI240034) · MUHAMMAD NOOR AZMEER BIN ABDUL HALIM (DI240013)  
*If your group agreed a different team allocation, update this list.*

**Owns:** the working spreadsheet decision model — **40 prototype marks** across formulas (6), weights/scoring (6), comparison & interpretation (10), SDG indicators (6), scenario/what-if & recommendation (4), plus supplying numbers to all teams.  
**Status:** workbook complete and verified (all key formulas recalculated with zero errors).

---

## Files in this folder

| File | Purpose |
|---|---|
| `BIT30303_DSS_Model.xlsx` | Complete final workbook — 9 sheets with live formulas, charts, data validation, conditional formatting. |
| `source/3bit30303_sdg12_dataset_template.xlsx` | Original course dataset template (illustrative/synthetic); kept for reference. **Do not copy its `Illustrative_Scores` sheet.** |

Reference handover: `../01_Report_Team/BIT30303_DSS_Handover.md` (or `.docx`) Section 8 (Excel Workbook Guide) and Appendix A (Formula Cheat Sheet).

---

## Workbook map (single source of truth)

| Sheet | What it does | Key cells |
|---|---|---|
| `README` | Guide, colour legend, editing rules, live headline results, assumptions/caveats | B36:B39 headline |
| `Demographic_Data` | 12 zones raw data + demand-index formula check + summary stats | A5:H17; summary stats |
| `Route_Alternatives` | Route raw data + live derived metrics (fuel/pax, cost/pax, pax/L, fuel per 1,000) | A5:K8 |
| `Model` | Criteria/weights/direction, raw measures, Min–Max scores, weighted contributions, ranking & recommendation | **E6:E9 inputs**; E10/F10 weight check; C24:E27 scores; D35/F35/H35 totals; **B43 recommended route**; D43 top score |
| `SDG_Indicators` | Indicators by route + baseline vs recommended live comparison | **B4 baseline dropdown** (default Route A); B5 recommended; B9:K11 indicators; B16:G25 comparison |
| `Scenarios` | 6 weight profiles with live weighted scores, winner & margin | **C5:F10 inputs**; G5:G10 sum checks; H5:J10 scores; L5:L10 winner; M5:M10 margin |
| `Sensitivity` | One-way sensitivity: Resource Efficiency weight 0%–60%; other weights derived in base 25:25:20 ratio | **A5:A17 inputs**; F5:H17 scores; I5:I17 winners; L5:L17 C−B gap |
| `Method_Check` | Ratio-to-Best alternate normalisation + comparison summary | B14:H16 method summary |
| `Results_Summary` | Live snapshot for report/mock-ups/slides: headline, ranking, SDG snapshot, scenario winners, key message | A5:C8; A12:H14; A18:E23; A27:D32; A35:H39 |

---

## Results expected under default settings

- **Recommended route:** Route C; **weighted score 75.00**; Route B 54.44; Route A 6.86.
- **Normalised scores (Min–Max):**
  - Route A: Resource 22.86, Demand 0, Accessibility 0, Cost 0
  - Route B: Resource 0, Demand 100, Accessibility 100, Cost 22.22
  - Route C: Resource 100, Demand 50, Accessibility 50, Cost 100
- **SDG 12.2 (Route C vs baseline Route A):** fuel/pax **−5.2%** (0.06429→0.06094), cost/pax **−2.0%** (RM0.44643→RM0.43750), daily pax **+14.3%**, population **+12.9%**, total fuel **+8.3%** (180→195 L), operating cost **+12.0%** (RM1,250→RM1,400).
- **Scenarios winners:** Base C; Equal C; SDG/resource C (82.50); Cost-priority C (80.00); Accessibility & demand priority B (69.44 vs C 67.50); Demand-led B (74.44 vs C 65.00).
- **Sensitivity:** Resource weight crossover ≈ **11.9%**; at 10% B leads 70.00 vs 67.86; at 15% C leads 69.64 vs 66.11.
- **Method check (Ratio-to-Best):** Route B 97.69 > Route C 94.66 > Route A 87.35 — disclose as limitation; Min–Max remains primary.

---

## How to edit / verify

1. **Yellow cells are editable inputs:** `Model!E6:E9`, `Scenarios!C5:F10`, `Sensitivity!A5:A17`, `SDG_Indicators!B4`. Never overwrite formula cells; if inserting rows/columns update dependent formulas.
2. **Weight checks:** Model E10 must equal 100% and F10 shows `OK — weights sum to 100%`; each scenario row G5:G10 `OK`; sensitivity rows E5:E17 `OK`.
3. **Recalculation:** workbook is set to `fullCalcOnLoad`. If a viewer shows blanks/zeros, open in Excel / LibreOffice Calc / Google Sheets and allow calculation or press F9.
4. **If weights or baseline change:** re-check `Results_Summary`, then notify Report, Mock-up and Slides teams so all deliverables stay consistent.
5. **Do not submit** the original `source/3bit30303_sdg12_dataset_template.xlsx` as the model; submit `BIT30303_DSS_Model.xlsx`.

---

## Model team next steps

- [x] Build working workbook with raw data + derived formulas
- [x] Criteria/weights justification, Min–Max normalisation, weighted totals, ranking
- [x] SDG indicators + baseline comparison
- [x] Scenarios, sensitivity and Ratio-to-Best check
- [x] Verify formulas / zero errors and share results with teams
- [ ] Keep workbook frozen unless the group agrees to change weights; if changed, update all teams and re-verify checks
- [ ] Provide short results summary/answers to report team's questions (use `Results_Summary`)
- [ ] Include workbook in final submission: `BIT30303_DSS_Model.xlsx`
