# BIT30303 DSS — Slides & Video Pitch Team Brief
**SDG 12.2 Public Transit Route Decision Support System — Presentation pitch (10 marks)**

| Item | Detail |
|---|---|
| Audience | Slides / Presentation team (coordinates deck + video; all 10 members speak) |
| Deliverables | Presentation slides (PPTX / Google Slides / PDF) + **video presentation pitch URL** |
| Marks | Presentation pitch **10 marks** = Clear explanation & appearance **4** + Team participation / all voices **4** + Communication & teamwork **2** |
| Due date | Week 14 — **21 December 2026** |
| Suggested video length | **10–12 minutes** (≈1 minute per member; adjust if lecturer specifies a different limit) |
| Companion files | `BIT30303_DSS_Model.xlsx`, `BIT30303_DSS_forReport.docx` / `.md`, `BIT30303_DSS_Mockup_Team_Brief.md` |
| Data case to present | Base weights **30 / 25 / 25 / 20**, **Min–Max** scoring, baseline **Route A**, **Route C recommended 75.00/100** |

> **Golden rule:** every slide, speaker and video segment must use the **same numbers** as the Excel `Results_Summary` sheet and the final mock-ups/report. If the group changes weights, update slides/mock-ups/video together before recording.

---

## Speaker assignments (10 members → 10 parts — every member speaks)

Every member owns **one unique speaking part** and speaks **once** in the video; no speaker is left out. The two 1:15 slots (opening and closing) balance the 10-member timing. Use full names + matric numbers on the title and closing slides.

| Slot | Full name | Matric no. | Slides | Part / segment | Target time |
|---:|---|---|---|---|---:|
| 1 | NURUL SHUHADA AMYLEA BINTI NORASIKIN @ AMRULLAH | AI250082 | 1–2 | Opening, problem & objectives | 1:15 |
| 2 | UMMU ALIFAH BINTI MOHAMAD ZAN | AI250214 | 3 | Dataset & preparation | 1:00 |
| 3 | MUHAMMAD HAZROLIZWAN BIN HAMDAN | DI240095 | 4 | Criteria & weights | 1:00 |
| 4 | MUHAMMAD HAIQAL BIN SUDERMAN | DI240056 | 5 | How the model works (Min–Max scoring) | 1:00 |
| 5 | MUHAMMAD DANIAL BIN SHAHARUDDIN | DI240034 | 6 | Results & ranking | 1:00 |
| 6 | MUHAMMAD NOOR AZMEER BIN ABDUL HALIM | DI240013 | 7 | Why Route C? Comparison & trade-offs | 1:00 |
| 7 | MUHAMMAD 'IZZAT BIN KHAIRUDIN | DI240020 | 8 | SDG 12.2 evaluation & evidence | 1:00 |
| 8 | MUHAMMAD SYIMIR BIN SHAHRIL | DI240043 | 9 | Scenarios, sensitivity & limitations | 1:00 |
| 9 | MUHAMMAD KHAIRUL IBAD BIN JIMA'AIN | CI250062 | 10–12 | DSS mock-up walkthrough (Screens 1–2, 3–4, 5–6) | 1:30 |
| 10 | MUHAMMAD IMAN MIKHAIL BIN HASHBULLAH | DI240028 | 13 | Recommendation, limitations & thank-you | 1:15 |

**Total speaking time:** ~11:00 with slide transitions. **Updated deck (19 Dec 2026):** final deck has **13 slides** — Slides 1–9 unchanged; Slides 10–12 are three larger mock-up slides (Screens 1–2, 3–4, 5–6); Slide 13 is Recommendation + Thank you/Q&A. If a member is absent on recording day, follow the lecturer's instructions and reassign their part before recording (do not remove anyone from the team list without approval).

---

## 1. What you must deliver (checklist)

- [ ] Slides: **13-slide improved deck** (16:9, consistent design, charts, exact numbers; mock-ups on slides 10–12; closing on slide 13)
- [ ] **All 10 members** have a named speaking segment (~60–75 seconds each) and speak in the video
- [ ] Presenter notes/script skeleton for each speaker (Section 5)
- [ ] Video pitch recorded in landscape 1080p, clear audio, all 10 speakers audible
- [ ] Video uploaded with a URL your lecturer can access (test in incognito / another account)
- [ ] URL pasted into submission document / shared folder
- [ ] Slide file saved and handed to project lead with final PDF export

Suggested file names:
`BIT30303_DSS_Presentation.pptx`, `BIT30303_DSS_Presentation.pdf`, `BIT30303_DSS_Video_URL.txt`

---

## 2. Golden numbers quick card (do not mix versions)

### 2.1 Criteria & weights
| Criterion | Metric | Direction | Weight |
|---|---|---|---:|
| Resource Efficiency | Fuel per passenger (L/pax) = Daily fuel ÷ Daily passengers | Lower better ↓ | 30% |
| Passenger Demand | Daily passengers (pax/day) | Higher better ↑ | 25% |
| Accessibility | Population served (people) | Higher better ↑ | 25% |
| Operating Cost | Cost per passenger (RM/pax) = Operating cost ÷ Daily passengers | Lower better ↓ | 20% |
| **Total** | | | **100% ✓** |

### 2.2 Raw route data and derived metrics
| Metric | Route A | Route B | Route C |
|---|---:|---:|---:|
| Distance (km) | 18 | 22 | 20 |
| Bus stops | 12 | 16 | 14 |
| Population served | 62,000 | 78,000 | 70,000 |
| Daily passengers | 2,800 | 3,600 | 3,200 |
| Daily fuel (L/day) | 180 | 235 | 195 |
| Operating cost (RM/day) | 1,250 | 1,600 | 1,400 |
| **Fuel per passenger (L/pax)** ↓ | **0.06429** | **0.06528** | **0.06094** |
| **Cost per passenger (RM/pax)** ↓ | **0.44643** | **0.44444** | **0.43750** |
| Passengers per litre (pax/L) ↑ | 15.556 | 15.319 | 16.410 |

### 2.3 Min–Max normalised scores and ranking
| Route | Resource Eff. | Passenger Demand | Accessibility | Operating Cost | Weighted Total | Rank |
|---|---:|---:|---:|---:|---:|---:|
| Route C | 100.00 | 50.00 | 50.00 | 100.00 | **75.00** | **1 — RECOMMENDED** |
| Route B | 0.00 | 100.00 | 100.00 | 22.22 | 54.44 | 2 |
| Route A | 22.86 | 0.00 | 0.00 | 0.00 | 6.86 | 3 |

Gaps from best: Route C 0.00; Route B −20.56; Route A −68.14.

### 2.4 Why Route C & trade-offs
- **Route C strengths:** best Resource Efficiency (100/100) and best Operating Cost (100/100); balanced demand/accessibility (50/50); lowest fuel per passenger and lowest cost per passenger.
- **Route B:** best demand (100) and accessibility (100), but worst fuel per passenger (0) and weak cost score (22.22).
- **Route A:** lowest absolute daily fuel (180 L) and cost (RM1,250) but lowest demand, accessibility, cost score; second-worst fuel per passenger.

### 2.5 SDG 12.2 evidence — Route C vs baseline Route A
| Indicator | Route A (baseline) | Route C | % change | Verdict |
|---|---:|---:|---:|---|
| Fuel per passenger (L/pax) — **primary** | 0.06429 | 0.06094 | **−5.2%** | Improves ✓ |
| Cost per passenger (RM/pax) | 0.44643 | 0.43750 | **−2.0%** | Improves ✓ |
| Daily passengers | 2,800 | 3,200 | **+14.3%** | Improves ✓ |
| Population served | 62,000 | 70,000 | **+12.9%** | Improves ✓ |
| Total daily fuel (L/day) | 180 | 195 | **+8.3%** | Worsens ⚠ trade-off |
| Operating cost (RM/day) | 1,250 | 1,400 | **+12.0%** | Worsens ⚠ trade-off |
| Bus stops | 12 | 14 | +16.7% | Improves |
| Route distance (km) | 18 | 20 | +11.1% | Contextual |

**Route C vs Route B (state as trade-off):** total daily fuel −17.0% (235→195 L), fuel per passenger −6.6%, operating cost −12.5%, cost per passenger −1.6%, **but** daily passengers −11.1% (3,600→3,200) and population served −10.3% (78,000→70,000).

### 2.6 Scenario and sensitivity results
| Scenario | Weights R/D/A/C | Route A | Route B | Route C | Winner | Margin |
|---|---|---:|---:|---:|---|---:|
| Base case (brief default) | 30/25/25/20 | 6.86 | 54.44 | 75.00 | Route C | 20.56 |
| Equal weights | 25/25/25/25 | 5.71 | 55.56 | 75.00 | Route C | 19.44 |
| SDG / resource-efficiency priority | 45/15/20/20 | 10.29 | 39.44 | 82.50 | Route C | 43.06 |
| Operating-cost priority | 20/20/20/40 | 4.57 | 48.89 | 80.00 | Route C | 31.11 |
| Accessibility & demand priority | 15/30/35/20 | 3.43 | 69.44 | 67.50 | Route B | 1.94 |
| Demand-led priority | 10/50/20/20 | 2.29 | 74.44 | 65.00 | Route B | 9.44 |

- **Robustness:** Route C wins **4 of 6** scenarios; Route B wins 2 when accessibility/demand dominate.
- **Sensitivity:** varying Resource Efficiency weight with other weights in base ratio (25:25:20), Route C overtakes Route B at **≈11.9%**. At 10% Resource weight, Route B leads 70.00 vs C 67.86; at 15%, Route C leads 69.64 vs B 66.11; at 30% C 75.00 vs B 54.44; at 60% C 85.71 vs B 31.11.
- **Normalisation caveat:** Ratio-to-Best check puts **Route B narrowly first: 97.69 vs Route C 94.66** (Route A 87.35). Min–Max is the primary stated method; disclose the caveat honestly.

### 2.7 Dataset facts (if asked)
- 12 Johor zones; total population **285,000**; peak-hour passengers **113,000**; 161 schools; 106 health facilities; average median age **30.3**.
- Top demand zones: Pasir Gudang 100.0 (14,000), Tebrau 85.7 (12,000), Iskandar Puteri 80.0 (11,200).
- **Data honesty line (say it):** “The dataset is the illustrative/synthetic dataset provided in the BIT30303 SDG 12 course template; it is not official Johor statistics, and all results are modelled estimates, not verified real-world SDG impact.”

---

## 3. Slide design system

- **Aspect ratio:** 16:9 widescreen (1920×1080 or 1280×720). Use one template/slide master for all slides.
- **Colours:** Navy `#1F3864` (titles/headers), mid blue `#2F5597` (accents/buttons), light blue `#D9E2F3` (boxes), white background `#FFFFFF` or very light `#F5F7FB`; Route colours: **A amber `#ED7D31`, B blue `#4472C4`, C green `#70AD47`**; positive badge `#E2EFDA` with `#375623` text; warning/trade-off `#FCE4D6` with `#843C0C` text.
- **Fonts:** Calibri or Arial (safe with MS Office); title 32–40 pt bold; body 18–24 pt; labels 14–18 pt; footer 10–12 pt. Never use text below 12 pt.
- **Layout:** title at top-left + slide number bottom-right; one key message per slide; max ~5–6 bullets or a chart + 2–3 takeaways; generous white space; consistent route legend on data slides.
- **Footer on data/result slides:** `Source: BIT30303 SDG 12 illustrative dataset template; authors' calculations | Modelled estimates — not verified real-world SDG impact`.
- **Charts:** label data values directly; show units on axes/titles (“Fuel per passenger (L/pax) — lower is better”); start score axes at 0; highlight Route C; do not use 3D or pie charts; use exact numbers from Section 2.
- **Title slide suggestion:** “A Decision Support System for Sustainable Public Transit Route Selection under SDG 12.2” — BIT30303 Decision Support System · Faculty of Computer Science and Information Technology, UTHM · Group [name] · 21 December 2026.

---

## 4. Slide-by-slide deck plan (11 slides, ~10.5–11 minutes)

| Slide | Title | Speaker | Time | Content & exact numbers | Visual |
|---|---|---|---:|---|---|
| 1 | Title slide | Nurul Shuhada Amylea (AI250082) | 0:20 | Project title, course, group name, SDG 12.2, date; all 10 member names + matric numbers listed in small text. Speaker welcomes and states team name. | Clean navy/white title slide with SDG 12.2 badge |
| 2 | The problem & objectives | Nurul Shuhada Amylea (AI250082) | 0:55 | City planners must choose a route balancing fuel/resource use, passenger demand, accessibility, cost. Objective: design DSS concept + spreadsheet model (no coding/functional prototype). Scope: 3 routes, 12 zones, SDG 12.2. | Problem statement boxes + 3 objective bullets; simple 3-route graphic |
| 3 | Dataset & preparation | Ummu Alifah (AI250214) | 1:00 | Dataset from BIT30303 template — **illustrative/synthetic**, not official statistics. 12 zones, 285,000 pop, 113,000 peak-hour pax. 3 routes raw data; derived **fuel/pax** and **cost/pax** from raw totals (not rounded template values). | Small route table (raw + derived metrics); synthetic-data disclaimer |
| 4 | Criteria & weights | Muhammad Hazrolizwan (DI240095) | 1:00 | 4 criteria + directions: Resource Efficiency 30% (L/pax ↓), Passenger Demand 25% (pax/day ↑), Accessibility 25% (population served ↑), Operating Cost 20% (RM/pax ↓); total 100%. Justify: efficiency is SDG 12.2 core; demand/accessibility social balance; cost constraint. | Four criterion cards with weights, metric, ↑/↓ direction |
| 5 | How the model works | Muhammad Haiqal (DI240056) | 1:00 | Min–Max normalisation formulas: lower-better (Max−Value)/(Max−Min)×100; higher-better (Value−Min)/(Max−Min)×100; weighted total Σ weight×score; rank. Worked example: Route C Resource =100; Route B Demand=100; Route B Cost=22.22. Mention ratio-to-best robustness check exists. | Formula card + normalised scores mini-table (or worked example callout) |
| 6 | Results & ranking | Muhammad Danial (DI240034) | 1:00 | Weighted totals: **Route C 75.00 (Rank 1)**, Route B 54.44 (Rank 2), Route A 6.86 (Rank 3); gaps −20.56 and −68.14. Explain weighted contributions: C gets 30 efficiency + 12.5 demand + 12.5 access + 20 cost. | Bar chart of weighted scores (0–100) + rank badges; Route C highlighted green |
| 7 | Why Route C? Comparison & trade-offs | Muhammad Noor Azmeer (DI240013) | 1:00 | C strong on both efficiency & cost (100/100); B strong on demand/accessibility (100/100) but fuel/pax worst (0) and cost score 22.22; A lowest on demand/access/cost. C lowest fuel/pax (0.06094) and cost/pax (RM0.43750); balanced coverage 3,200 pax, 70,000 pop. | Three-column comparison cards (C recommended, B coverage, A low totals) with key numbers |
| 8 | SDG 12.2 evaluation & evidence | Muhammad 'Izzat (DI240020) | 1:00 | Target 12.2 quote. Primary evidence C vs baseline A: fuel/pax 0.06429→0.06094 (**−5.2%**), cost/pax 0.44643→0.43750 (**−2.0%**), daily pax +14.3%, population +12.9%. **Honest trade-offs:** total daily fuel +8.3% (180→195 L), operating cost +12.0% (1,250→1,400). Vs B: fuel/pax −6.6%, total fuel −17.0% but pax −11.1%, population −10.3%. Modelled estimate from illustrative data. | KPI change cards green (improvements) + amber (total fuel/cost); fuel/pax bar chart A/B/C |
| 9 | What-if, scenarios & limitations | Muhammad Syimir (DI240043) | 1:00 | Six weight scenarios: C wins 4/6 (base 75, equal 75, SDG 82.5, cost 80); B wins accessibility & demand priority (B 69.44 vs C 67.50) and demand-led (B 74.44 vs C 65). Sensitivity: C stays first for Resource weight ≥ **≈11.9%**; at 10% B leads 70.00 vs 67.86. **Caveat:** Ratio-to-Best puts B narrowly first (97.69 vs 94.66); disclose as limitation. | Scenario mini-table (winner highlighted) + line chart of scores vs Resource weight with 11.9% crossover marker |
| 10 | DSS interface — Data and Analysis | Muhammad Khairul Ibad (CI250062) | 0:25 | Static mock-ups Screen 1 (problem overview/data summary) and Screen 2 (demographic & passenger-demand analysis); values match Excel model; not a live system. | Two large mock-up images with captions |
| 11 | DSS interface — Route Comparison and Scoring | Muhammad Khairul Ibad (CI250062) | 0:30 | Screen 3 (route alternatives & comparison) and Screen 4 (criteria, weights, 100% check, scores & ranking); explain transparent weighting and Route C rank 1. | Two large mock-up images with captions |
| 12 | DSS interface — SDG 12.2 Evaluation and Recommendation | Muhammad Khairul Ibad (CI250062) | 0:35 | Screen 5 (SDG 12.2 baseline comparison/trade-offs) and Screen 6 (recommendation/scenarios/sensitivity); static mock-ups only. | Two large mock-up images with captions |
| 13 | Recommendation, limitations & thank you | Muhammad Iman Mikhail (DI240028) | 1:15 | Recommendation Route C 75.00; limitations (synthetic data, no capacity/timetable/emissions, method/weight sensitivity, usability caveat); next-step data; thank you/Q&A; all 10 names/matric. | Recommendation card + limitations/next steps + Thank you / Q&A |

**Total speaking time:** 0:20 (slide 1) + 0:55 (slide 2) + 8 × 1:00 (slides 3–10) + 1:15 (slide 11) = **10 min 30 s**; with slide transitions allow **10.5–11.5 min** (target 10–12 min). If your lecturer sets a shorter limit (e.g., 5–8 min), keep slides 1, 5, 6, 8, 9, 11 and have members combine/cut detail while still giving all 10 a brief voice (or use fast hand-offs); confirm the required duration with the lecturer first.

Optional **Slide 12 — References** (not spoken; shown if lecturer expects sources): list the report’s 7+ IEEE-style verified references. Do not invent citations.

---

## 5. Speaker notes / script skeleton (each member ≈130–170 words per minute)

Use these as talking points, not a word-for-word read. Each member should say their name and hand off cleanly to the next.

**1. Nurul Shuhada Amylea (AI250082) — Slides 1–2 (≈1:15)**
> “Good [morning/afternoon], we are Group [X], and I’m Nurul Shuhada Amylea. Our project designs a Decision Support System concept for sustainable public transit route selection under SDG 12.2. City planners must balance resource use, passenger demand, accessibility and operating cost when choosing a bus route. Our objectives are to analyse the illustrative 12-zone, 3-route dataset, build a transparent weighted-scoring model in Excel, design six DSS interface mock-ups, and evaluate the recommended route’s contribution to SDG 12.2. Next, [Ummu Alifah] will explain the dataset and preparation.”

**2. Ummu Alifah (AI250214) — Slide 3 (≈60 s)**
> “Our data come from the BIT30303 SDG 12 dataset template — an illustrative, synthetic dataset, not official Johor statistics. It covers 12 zones with 285,000 residents and 113,000 peak-hour passengers, and three routes: A, B and C. From raw daily fuel, cost and passenger totals we derived fuel per passenger, cost per passenger and passengers per litre. For example, fuel per passenger is 0.06429 for A, 0.06528 for B and 0.06094 for C. We did not copy the template’s example scores because they contradict the raw data. Next, [Muhammad Hazrolizwan] covers our criteria and weights.”

**3. Muhammad Hazrolizwan (DI240095) — Slide 4 (≈60 s)**
> “We evaluate four criteria. Resource Efficiency uses fuel per passenger and is weighted 30% — lower is better — because efficient resource use is the core of SDG 12.2. Passenger Demand uses daily passengers at 25%, higher is better. Accessibility uses population served at 25%, higher is better. Operating Cost uses cost per passenger at 20%, lower is better. This reflects SDG 12.2 priority while balancing service and financial constraints. The weights total 100%, and we also test alternative weight profiles. [Muhammad Haiqal] will show how the model scores the routes.”

**4. Muhammad Haiqal (DI240056) — Slide 5 (≈60 s)**
> “We use Min–Max normalisation to convert different units into 0–100 scores, where 100 is best. For cost-type criteria like fuel per passenger, score equals max minus value divided by max minus min, times 100. For benefit criteria like passenger demand, it is value minus min over max minus min, times 100. We then multiply each score by its weight and sum. For example, Route C gets 100 on Resource Efficiency; Route B gets 100 on Passenger Demand; Route B gets 22.22 on Operating Cost. We also ran a Ratio-to-Best check for robustness. [Muhammad Danial] will present the ranking.”

**5. Muhammad Danial (DI240034) — Slide 6 (≈60 s)**
> “Under the base weights and Min–Max scoring, Route C ranks first with 75.00 out of 100. Route B is second with 54.44, 20.56 points behind, and Route A is third with 6.86. Route C’s total comes from 30 points on Resource Efficiency, 12.5 on Passenger Demand, 12.5 on Accessibility and 20 on Operating Cost. Route B gains 25 + 25 on demand and accessibility plus 4.44 on cost, but zero on efficiency. Route A only earns 6.86 on efficiency. [Muhammad Noor Azmeer] explains why Route C is the recommendation.”

**6. Muhammad Noor Azmeer (DI240013) — Slide 7 (≈60 s)**
> “Route C wins because it is the only route that scores 100 on both resource efficiency and operating cost — its fuel per passenger is 0.06094 litres and cost per passenger is RM0.43750, both the lowest. It also has balanced service: 3,200 daily passengers and 70,000 residents served. Route B serves more passengers, 3,600, and 78,000 residents, but has the highest fuel per passenger at 0.06528. Route A has the lowest absolute fuel and cost, but serves the fewest passengers and residents and has a higher cost per passenger than C. [Muhammad 'Izzat] will quantify the SDG 12.2 impact.”

**7. Muhammad 'Izzat (DI240020) — Slide 8 (≈60 s)**
> “For SDG 12.2, compared with baseline Route A, Route C reduces fuel per passenger by 5.2%, from 0.06429 to 0.06094 litres, and cost per passenger by 2.0%, from RM0.44643 to RM0.43750. It also serves 14.3% more daily passengers and 12.9% more population. Importantly, total daily fuel rises 8.3% and total operating cost rises 12.0% — so the SDG contribution is efficiency per passenger, not absolute fuel reduction. Compared with Route B, Route C uses 17% less total fuel and 6.6% less fuel per passenger, but serves 11.1% fewer passengers and 10.3% less population. These are modelled estimates from illustrative data, not verified real-world impact. [Muhammad Syimir] will discuss what-if scenarios.”

**8. Muhammad Syimir (DI240043) — Slide 9 (≈60 s)**
> “Our model is transparent and testable. Across six weight scenarios, Route C wins four: base case, equal weights, SDG priority and cost priority. Route B wins two when accessibility and demand are prioritised — 69.44 versus 67.50 — or demand is dominant — 74.44 versus 65. In our sensitivity analysis, Route C overtakes Route B once Resource Efficiency weight rises above about 11.9%; at 10% Route B leads 70.00 to 67.86. We also disclose that an alternative Ratio-to-Best normalisation puts Route B narrowly first, 97.69 to 94.66. We report that honestly as a limitation while justifying Min–Max as our primary method. [Muhammad Khairul Ibad] will show the DSS mock-ups.”

**9. Muhammad Khairul Ibad (CI250062) — Slide 10 (≈60 s)**
> “Our DSS concept has six static screens. Screen 1 summarises the problem and data. Screen 2 explores demographics and passenger demand. Screen 3 compares route raw and derived metrics. Screen 4 lets a planner adjust criteria weights, with a 100% check, and shows normalised scores, weighted totals and the Route C recommendation at 75.00. Screen 5 evaluates SDG 12.2 indicators against baseline Route A, including the 5.2% fuel-per-passenger improvement and the total fuel trade-off. Screen 6 presents the recommendation with what-if sliders, scenario comparison and the sensitivity crossover. Labels and disclaimers make the mock-ups clear; no functional coding is claimed. [Muhammad Iman Mikhail] will conclude.”

**10. Muhammad Iman Mikhail (DI240028) — Slide 11 (≈1:15)**
> “To conclude: our model recommends Route C under the base weights and Min–Max scoring with 75.00 out of 100, because it has the lowest fuel use and operating cost per passenger, while serving more passengers and population than Route A. Its estimated SDG 12.2 contribution is a 5.2% fuel-per-passenger reduction versus baseline Route A, with a 2.0% lower cost per passenger — but total fuel and cost rise, and Route B becomes preferable if accessibility and demand are prioritised. Limitations include illustrative data, missing capacity, timetable and emissions data, and sensitivity to normalisation. Further evidence would need automatic passenger counts, load factors, fuel or kWh telemetry and operating cost breakdown. Thank you — we are happy to take questions. Our team members are Nurul Shuhada Amylea, Ummu Alifah, Muhammad Hazrolizwan, Muhammad Haiqal, Muhammad Danial, Muhammad Noor Azmeer, Muhammad 'Izzat, Muhammad Syimir, Muhammad Khairul Ibad and Muhammad Iman Mikhail.”

**Handoff phrases to rehearse:**
- “Next, [Name] will explain …”
- “Thank you, [Name]. I’ll now cover …”
- “As [Name] showed, …”
- End each segment with a clear pause; the next speaker unmutes/starts immediately (trim gaps in editing if needed).

---

## 6. Chart & table specs for slides

### Slide 6 — Weighted score bar chart
| Route | Weighted score |
|---|---:|
| Route A | 6.86 |
| Route B | 54.44 |
| Route C | 75.00 |

Vertical or horizontal bar chart, y-axis 0–100, value labels, Route C green and annotated “Recommended — Rank 1”, A amber, B blue. Optional small rank table beside chart.

### Slide 7 — Comparison strip (optional grouped bars)
Use raw derived indicators: fuel/pax (0.06429, 0.06528, 0.06094) and cost/pax (0.44643, 0.44444, 0.43750) — or just use three large route cards; avoid two charts with different axes in one confusing chart. If using bars, normalise/annotate units clearly.

### Slide 8 — SDG change cards (recommended over a crowded chart)
- Green improvement cards: `Fuel/pax −5.2% (0.06429 → 0.06094 L)`; `Cost/pax −2.0% (RM0.44643 → RM0.43750)`; `Passengers +14.3%`; `Population +12.9%`.
- Amber trade-off cards: `Total fuel +8.3% (180 → 195 L/day)`; `Operating cost +12.0% (RM1,250 → RM1,400/day)`.
- Optional bar chart of fuel/pax A/B/C with value labels and “lower is better ↓”.

### Slide 9 — Scenario & sensitivity
- Left: compact scenario table (Section 2.6) with winner highlighted and margin.
- Right: line chart data from Excel `Sensitivity` sheet; key points to plot:

| Resource weight | Route A | Route B | Route C |
|---:|---:|---:|---:|
| 0% | 0.00 | 77.78 | 64.29 |
| 5% | 1.14 | 73.89 | 66.07 |
| 10% | 2.29 | 70.00 | 67.86 |
| 15% | 3.43 | 66.11 | 69.64 |
| 20% | 4.57 | 62.22 | 71.43 |
| 30% | 6.86 | 54.44 | 75.00 |
| 40% | 9.14 | 46.67 | 78.57 |
| 50% | 11.43 | 38.89 | 82.14 |
| 60% | 13.71 | 31.11 | 85.71 |

Mark base 30% and crossover **≈11.9%**; annotate “C wins ≥15% in tested base-proportional rows; B wins below ≈11.9%”. Add small footnote: “Other weights derived in base ratio Demand:Accessibility:Cost = 25:25:20.”

### Slide 10 — Mock-up collage
Request final PNGs from Mock-up team by **18 Dec**: six screen images (`Screen1_Overview.png` … `Screen6_Recommendation_WhatIf.png`) + flow image. Place six thumbnails with short labels (title + purpose) and arrows for flow; highlight Screens 4, 5 and 6 as the key decision-support value. Do not copy low-quality phone photos of Figma; use exported PNGs.

---

## 7. Video pitch plan

### 7.1 Format and setup
- **One continuous recording** (preferred) or stitched segments; length 10–12 min; 16:9 landscape; **1920×1080** (or 1280×720 minimum); MP4 export.
- Platform: Zoom / Google Meet / Microsoft Teams (record to cloud/local) or OBS/QuickTime/PowerPoint recording; whichever your lecturer accepts. Test recording 2 minutes first.
- **All 10 members present and audible**; they may join from one room or remotely. Each speaker shows name (on-screen lower third or slide label) and says their name at the start of their segment.
- Share the slides in **presentation/slideshow mode**, not edit mode; hide presenter notes/chat/notifications; silence phones; use earphones/mic if available; quiet room, good front lighting; record in a stable internet environment.
- If a member cannot attend live recording, record their segment separately with the same slide and stitch in editing — but try to keep natural flow and confirm all 10 voices are clearly included.
- Include **captions/subtitles** if easy (improves clarity/accessibility) and ensure text on slides remains readable in video.
- Keep the recording file/backups; upload to lecturer-specified platform. If none specified: YouTube (Unlisted) or Google Drive with link sharing “Anyone with the link can view”. Set video title/description with course, group and SDG 12.2. **Test the URL in incognito/another browser/account before submitting.**

### 7.2 Rehearsal plan
1. **Dry run 1 (Dec 19):** read through with slides to check flow/timing; adjust any slide that is too dense.
2. **Dry run 2 (Dec 20 morning):** full timed run with screen share and handoffs; ensure each member finishes within ~60–75 s; check audio/recording settings.
3. **Record final (Dec 20):** record in one take if comfortable; re-record only if audio/slide issues occur. Watch the recording after to check all 10 voices included and numbers are correct.
4. **Upload & test (Dec 20/21):** upload, set permissions, test URL, paste into `BIT30303_DSS_Video_URL.txt` and submission.

---

## 8. Coordination and day-by-day timeline

| Date | Slides/Presentation team action | Dependencies |
|---|---|---|
| **Mon 15 Dec** | Confirm 10 speaker assignments/order; create slide template + colour styles; draft title/outline; request final numbers from `Results_Summary` | Read this brief + Handover Sections 1, 7, 11 |
| **Tue 16 Dec** | Build slides 1–9 skeleton with exact numbers; create chart data from Section 2; draft speaker notes | Excel model ready (done) |
| **Wed 17 Dec** | Complete slides 5–9 content; make charts; draft slide 11; check each speaker's script | Confirm final base weights still 30/25/25/20 |
| **Thu 18 Dec** | Receive mock-up PNGs + flow from Mock-up team; build slide 10 collage; finalize references slide if needed; first full deck review with group | Mock-up team delivers exports by 18 Dec |
| **Fri 19 Dec** | Full dry run with screen share; trim slides/notes as needed; fix visual issues; check all numbers against `Results_Summary` and report | Report/mock-up numbers consistent |
| **Sat 20 Dec** | Timed rehearsal + record video; upload; test URL; complete QA checklist | All 10 members available |
| **Sun 21 Dec** | Hand over PPTX/PDF + video URL + backup recording to project lead; submit | Project lead submission |

---

## 9. Q&A preparation (likely questions from lecturer/classmates)

| Likely question | Suggested answer (consistent with report) |
|---|---|
| Why recommend Route C over Route B? | It has the lowest fuel per passenger (0.06094 L) and cost per passenger (RM0.43750), scoring 100/100 on both efficiency and operating cost; Route B has more passengers/residents but is least fuel-efficient per passenger and highest total fuel (235 L). If accessibility/demand dominate weights, Route B overtakes C — we show that trade-off. |
| Why not Route A? It has the lowest total fuel and cost. | Route A serves fewest passengers (2,800) and population (62,000), has the highest cost per passenger (RM0.44643) and worst resource-efficiency ranking after B; per-passenger performance matters, not just absolute totals. |
| Why weights 30/25/25/20? | They follow the brief’s starting values and reflect SDG 12.2 priority on resource efficiency, with demand, accessibility and cost balancing social and financial needs; weights are editable and tested in scenarios. |
| Why Min–Max? What about sensitivity? | Min–Max is transparent and converts mixed units to 0–100 with best=100/worst=0; a Ratio-to-Best check is included and puts Route B narrowly first (97.69 vs 94.66) — disclosed as a limitation; weights sensitivity also tested. |
| Is the data real? Can you claim SDG impact? | No — it is the illustrative/synthetic course template dataset, not official statistics; results are modelled estimates only, not verified real-world SDG 12.2 impact. |
| Why does total fuel increase for Route C vs A? | Route C serves 14.3% more passengers and 12.9% more population; SDG 12.2 gain here is fuel efficiency per passenger (−5.2%) and cost per passenger (−2.0%), while total fuel +8.3% / operating cost +12.0% is an explicit trade-off. |
| Did you build an app/system? | No programming or functional prototype is required; we built a working spreadsheet decision model + static labelled Figma mock-ups of the proposed DSS interface. |
| What further data is needed? | Automatic passenger counts/load factors and vehicle capacity, timetable/vehicle-km, fuel or kWh telemetry, emissions factors, detailed operating-cost breakdown, zone-to-route mapping and equity indicators. |

---

## 10. Final QA checklist before submitting

- [ ] **All 10 members** appear by name in the deck/speaker list and speak clearly in the video (team participation 4 marks)
- [ ] Opening and closing are clear, speakers introduce themselves and hand off smoothly (teamwork 2 marks)
- [ ] Numbers match `Results_Summary`: C 75.00, B 54.44, A 6.86; fuel/pax −5.2%; cost/pax −2.0%; pax +14.3%; pop +12.9%; total fuel +8.3%; cost +12.0%; C vs B −17.0% fuel/pax −6.6% / pax −11.1%
- [ ] Slide 9 states scenario results (C wins 4/6; B wins 2), threshold ≈11.9%, and Ratio-to-Best caveat (B 97.69 vs C 94.66)
- [ ] Every data/result slide shows units, direction of improvement, and synthetic-data/model-estimate disclaimer
- [ ] No unsupported claims (“achieves SDG 12.2”, “reduces emissions”, “official data”)
- [ ] Mock-up collage uses final PNG exports from Mock-up team (not low-res screenshots)
- [ ] Readability checked: minimum 18–24 pt body, no overflowing text, consistent colours/route coding, slide numbers
- [ ] Video: landscape, clear audio from all speakers, slides visible and readable, no notifications/chat, duration 10–12 min (or lecturer limit), file/URL accessible
- [ ] Video URL tested in incognito/another browser; permissions set; URL saved in submission/shared folder
- [ ] Files named consistently, final PDF exported, backup copy kept, delivered to project lead by 21 Dec 2026

---

## 11. Do / Don't

**Do:** use the golden numbers; tell the story as problem → data → criteria → model → results → SDG evidence → what-if → mock-ups → conclusion; show honest trade-offs and limitations; give every member a meaningful ~1-minute segment; rehearse handoffs; put disclaimers on data slides; state source of mock-ups.

**Don't:** read bullet points word-for-word; put paragraphs on slides; skip the Route B/ratio caveat; claim real-world verified impact; mix weights/scenarios or rounded template values (0.06/0.45) with exact numbers; let one person dominate; record vertical phone video with poor audio; use unlicensed images or fake references; leave the video URL private/untested.

*For full report/mock-up details see `BIT30303_DSS_Handover.md` Sections 1, 7 and 11 and Appendix C. For exact live values open `BIT30303_DSS_Model.xlsx` → `Results_Summary`.*
