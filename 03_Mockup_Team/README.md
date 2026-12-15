# 03 — Mock-up / UI-UX Design Team

**Team members:** MUHAMMAD 'IZZAT BIN KHAIRUDIN (DI240020) · MUHAMMAD SYIMIR BIN SHAHRIL (DI240043)  
*If your group agreed a different team allocation, update this list.*

**Owns:** static DSS interface mock-ups in **Figma** — **8 marks** for interface mock-ups & usability (plus contributing design content to the report’s Analysis & Design section).  
**Due:** final exports to Report & Slides teams by **18–19 December 2026**; overall submission **21 December 2026**.

---

## Files in this folder

| File | Purpose |
|---|---|
| `BIT30303_DSS_Mockup_Team_Brief.md` | Full Figma brief — exact screen specs, golden numbers, design tokens, callout labels, export/handover checklist. Read this first. |
| `exports/` | Put final PNG exports here: `Screen1_Overview.png`, `Screen2_Demographics.png`, `Screen3_Alternatives.png`, `Screen4_Scoring.png`, `Screen5_SDG.png`, `Screen6_Recommendation_WhatIf.png`, `ScreenFlow.png` + `README_mockup_handover.md`. |
| `../02_Model_Team/BIT30303_DSS_Model.xlsx` | Source of truth for all numbers — check `Results_Summary` before/after export. |
| `../01_Report_Team/BIT30303_DSS_Handover.md` | Extra context: Section 6 (SDG), Section 9.5 (Analysis & Design), Section 10 (screen specs). |

---

## Deliverables (summary)

1. **Figma file** named `BIT30303_DSS_Mockups` with pages: cover/guide, 6 screens, screen flow, components/tokens, report handover.
2. **6 static screens** (1440 × 1120 export frame = 1440 × 1024 app viewport + 96 px callout legend strip):
   - Screen 1 — Problem Overview & Data Summary
   - Screen 2 — Demographic & Passenger-Demand Analysis
   - Screen 3 — Route Alternatives & Comparison
   - Screen 4 — Criteria, Weights, Scores & Ranking
   - Screen 5 — Resource-Efficiency & SDG 12.2 Evaluation
   - Screen 6 — Recommendation & What-if / Scenario Comparison
3. Each screen: numbered callouts ①–⑥ + legend strip inside exported frame; footer disclaimer.
4. **Screen-flow page** (Figure for report/slides).
5. **PNG exports at 2×** in `exports/` + one-page caption/legend handover for Report Team.

---

## Golden numbers to use (default base case — exact)

- **Weights:** Resource Efficiency 30% ↓, Passenger Demand 25% ↑, Accessibility 25% ↑, Operating Cost 20% ↓ (total 100% ✓)
- **Scores/ranking:** **Route C 75.00 (Rank 1, RECOMMENDED)** · Route B 54.44 · Route A 6.86
- **Raw derived values:**
  - Fuel/pax (L): A **0.06429**, B **0.06528**, C **0.06094**
  - Cost/pax (RM): A **0.44643**, B **0.44444**, C **0.43750**
  - Passengers/day: A 2,800 · B 3,600 · C 3,200
  - Population served: A 62,000 · B 78,000 · C 70,000
  - Daily fuel (L): A 180 · B 235 · C 195 | Operating cost (RM/day): A 1,250 · B 1,600 · C 1,400
- **Min–Max scores:**
  - A: Resource 22.86, Demand 0, Access 0, Cost 0
  - B: Resource 0, Demand 100, Access 100, Cost 22.22
  - C: Resource 100, Demand 50, Access 50, Cost 100
- **Route C vs baseline Route A (SDG):** fuel/pax **−5.2%**; cost/pax **−2.0%**; daily pax **+14.3%**; population **+12.9%**; **trade-off:** total fuel **+8.3%** (180→195 L), operating cost **+12.0%** (RM1,250→RM1,400).
- **Route C vs B:** total fuel −17.0%; fuel/pax −6.6%; cost/pax −1.6%; operating cost −12.5%; daily pax −11.1%; population −10.3%.
- **Scenario winners:** Base C 75.0; Equal C 75.0; SDG C 82.5; Cost C 80.0; Accessibility & demand B 69.44 (C 67.5); Demand-led B 74.44 (C 65.0).
- **Sensitivity:** crossover **≈11.9%** Resource Efficiency weight; at 10% B 70.00 vs C 67.86; at 15% C 69.64 vs B 66.11.
- **Ratio-to-Best caveat:** Route B narrowly first 97.69 vs Route C 94.66 (Route A 87.35) — include small robustness note on Screen 6.

**Never** copy `Illustrative_Scores`; never use rounded template values 0.06/0.45; never claim verified real-world SDG impact.

---

## Design & export reminders

- Colours: Navy `#1F3864`, mid blue `#2F5597`, light blue `#D9E2F3`, bg `#F5F7FB`; Route A `#ED7D31`, Route B `#4472C4`, Route C `#70AD47`; positive `#375623` on `#E2EFDA`; warning `#843C0C` on `#FCE4D6`.
- Frame names & file names consistent; include “City Planner” role chip and “MOCK-UP — static interface concept” badge.
- No login page/database/live GPS/functional app claims; static mock-ups only.
- Put final Figma link and export list in `exports/README_mockup_handover.md`.
- Notify Report & Slides teams as soon as PNGs are ready (Slides needs them by **18 Dec**).

---

## Checklist

- [ ] Figma file + pages created; components/tokens set
- [ ] Screens 1–6 built with exact values and callout legends
- [ ] Screen flow page created
- [ ] Usability checklist (12 items in brief Section 8) ticked
- [ ] PNGs exported 2× to `exports/` with correct names
- [ ] Captions/legend handover written for Report Team
- [ ] Report Team confirms images placed/integrated; Slides receives collage assets
