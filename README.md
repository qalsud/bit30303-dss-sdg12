# BIT30303 DSS — Sustainable Public Transit Route Decision Support (SDG 12.2)

**Course:** BIT30303 Decision Support System — Faculty of Computer Science and Information Technology, Universiti Tun Hussein Onn Malaysia (UTHM)  
**Project:** DSS Design and Decision Analysis for Sustainable Public Transit — SDG 12.2 (Target 12.2)  
**Due date:** Week 14 — **21 December 2026**  
**Repository:** Private working repo for the 10-member group project. Contains student names and matric numbers — do not make public.

> **Status:** Spreadsheet decision model and handover materials are complete (verified formulas, zero calculation errors). Report, mock-ups, slides and video are the remaining deliverables to be completed by the four teams.

---

## Key result (default base case — weights 30 / 25 / 25 / 20, Min–Max scoring)

| Rank | Route | Weighted Score | Primary evidence |
|---:|---|---:|---|
| **1** | **Route C — RECOMMENDED** | **75.00** | Lowest fuel/passenger **0.06094 L** and cost/passenger **RM0.43750**; balanced coverage (3,200 pax/day; 70,000 population) |
| 2 | Route B | 54.44 | Strongest demand (3,600 pax/day) & accessibility (78,000), but highest fuel/passenger 0.06528 L |
| 3 | Route A | 6.86 | Lowest absolute fuel/cost totals, but weakest service coverage and cost/passenger |

**SDG 12.2 evidence — Route C vs baseline Route A:** fuel per passenger **−5.2%**; cost per passenger **−2.0%**; daily passengers **+14.3%**; population served **+12.9%**.  
**Trade-offs vs Route A:** total daily fuel **+8.3%** (180→195 L) and operating cost **+12.0%** (RM1,250→RM1,400).  
**Robustness:** Route C wins 4 of 6 weight scenarios; Route B wins 2 when accessibility/demand are prioritised. Ratio-to-Best alternative scoring puts Route B narrowly first (97.69 vs 94.66) — disclosed as a limitation.  
**Data honesty:** dataset is illustrative/synthetic from the BIT30303 SDG 12 dataset template — not official Johor statistics; results are modelled estimates, not verified real-world SDG impact.

---

## Team structure & folder map (4 teams)

The files are separated into the four working teams (3 + 3 + 2 + 2 members). Member allocation follows the earlier split and the order of the provided name list — edit the READMEs if your group agreed a different allocation.

| Team folder | Members | Owns | Main files |
|---|---|---|---|
| [`01_Report_Team`](01_Report_Team/) | NURUL SHUHADA AMYLEA BINTI NORASIKIN @ AMRULLAH (AI250082)<br>UMMU ALIFAH BINTI MOHAMAD ZAN (AI250214)<br>MUHAMMAD HAZROLIZWAN BIN HAMDAN (DI240095) | AITCS report (10–15 pages): intro, related work, methodology, design, results, SDG section, references, formatting & submission | `BIT30303_DSS_forReport.docx` (formatted handover document), `BIT30303_DSS_Handover.md` (full handover content), source template/brief/rubric in `source/` |
| [`02_Model_Team`](02_Model_Team/) | MUHAMMAD HAIQAL BIN SUDERMAN (DI240056)<br>MUHAMMAD DANIAL BIN SHAHARUDDIN (DI240034)<br>MUHAMMAD NOOR AZMEER BIN ABDUL HALIM (DI240013) | Spreadsheet model, formulas, weights/scoring, ranking, SDG indicators, scenarios, sensitivity, method check | `BIT30303_DSS_Model.xlsx`, original `source/3bit30303_sdg12_dataset_template.xlsx` |
| [`03_Mockup_Team`](03_Mockup_Team/) | MUHAMMAD 'IZZAT BIN KHAIRUDIN (DI240020)<br>MUHAMMAD SYIMIR BIN SHAHRIL (DI240043) | Figma UI mock-ups (6 labelled screens), screen flow, usability labels, PNG exports for report/slides | `BIT30303_DSS_Mockup_Team_Brief.md`, `exports/` |
| [`04_Results_SDG_Slides_Team`](04_Results_SDG_Slides_Team/) | MUHAMMAD KHAIRUL IBAD BIN JIMA'AIN (CI250062)<br>MUHAMMAD IMAN MIKHAIL BIN HASHBULLAH (DI240028) | Results/SDG narrative support, slide deck, video pitch (all 10 members speak) | `BIT30303_DSS_Slides_Team_Brief.md`, `slides/`, `video/` |

### Cross-team workflow
- The **Model Team** workbook is the single source of truth for every number (`Results_Summary` sheet).
- **Report Team** compiles the report using the handover docs + output from other teams; due 21 Dec 2026.
- **Mock-up Team** supplies six PNG screens + flow figure to Report Team (by 18–19 Dec) and Slides Team (by 18 Dec).
- **Results/SDG/Slides Team** coordinates deck + video recording; all 10 members speak in the video (speaker parts assigned in `BIT30303_DSS_Slides_Team_Brief.md`).
- **If any weight is changed in the workbook:** update report, mock-ups and slides together before final submission/recording.

---

## Deliverables checklist (course requirement)

- [ ] Report 10–15 pages, AITCS format, ≥7 references (2021–2026; Related Work sources 2020–2025)
- [ ] Labelled DSS interface mock-ups (6 static screens)
- [ ] Spreadsheet decision model with working formulas, weights, scoring, ranking and scenario/what-if analysis — **done**
- [ ] Presentation slides
- [ ] Video presentation pitch URL (all members speak)
- [ ] Final submission (Week 14 — 21 Dec 2026), 90 marks total (Report 40 / Prototype 40 / Presentation 10)

---

## Hard rules / data honesty (all teams)

- **Do NOT use** the template's `Illustrative_Scores` sheet — its values contradict the raw route data; all scores are derived by formulas in the model.
- Use exact derived values: fuel/passenger **0.06429 (A) / 0.06528 (B) / 0.06094 (C)**; cost/passenger **RM0.44643 / RM0.44444 / RM0.43750**.
- Dataset is the **illustrative/synthetic** BIT30303 SDG 12 dataset template — label it as such; do not claim official Johor statistics or verified real-world SDG impact.
- State the trade-off honestly: Route C improves efficiency per passenger but total daily fuel rises 8.3% and operating cost 12.0% vs Route A.
- Disclose normalisation sensitivity: Ratio-to-Best puts Route B narrowly ahead (97.69 vs 94.66); Min–Max is justified as primary.
- Follow AITCS template: A4, 1-inch margins, Times New Roman 11, IEEE `[1]` references, min 7 references, no blogs/YouTube/Wikipedia/social media/forums. Verify every reference — never fabricate citations.

---

## Repository layout

```
bit30303-dss-sdg12/
├── README.md                          ← this file
├── .gitignore
├── 01_Report_Team/
│   ├── README.md
│   ├── BIT30303_DSS_forReport.docx    ← comprehensive handover document (formatted)
│   ├── BIT30303_DSS_Handover.md       ← same content in Markdown
│   └── source/
│       ├── 1bit30303articletemplateaitcs.docx
│       ├── 2bit30303_revised_dss_project_sdg12.pdf
│       └── 4bit30303projectrubricsdg12.pdf
├── 02_Model_Team/
│   ├── README.md
│   ├── BIT30303_DSS_Model.xlsx
│   └── source/
│       └── 3bit30303_sdg12_dataset_template.xlsx
├── 03_Mockup_Team/
│   ├── README.md
│   ├── BIT30303_DSS_Mockup_Team_Brief.md
│   └── exports/                       ← put final PNG screens + flow here
└── 04_Results_SDG_Slides_Team/
    ├── README.md
    ├── BIT30303_DSS_Slides_Team_Brief.md
    ├── slides/                        ← final PPTX/PDF here
    └── video/                         ← video URL/notes/backup here
```

**Prepared:** 15 December 2026 · **Private repository — contains personal names and matric numbers; keep access restricted to group members and lecturer.**
