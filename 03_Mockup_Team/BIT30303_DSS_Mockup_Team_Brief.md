# BIT30303 DSS — Mock-up Team Brief (Figma)
**SDG 12.2 Public Transit Route Decision Support System — 6 static interface screens**

| Item | Detail |
|---|---|
| Audience | Mock-up / UI-UX team (Group 3 — 2 members) |
| Tool | Figma (Figma Design; free tier is enough) |
| Deliverable value | Interface mock-ups & usability — **8 marks** (Prototype rubric, 40 marks total) |
| Due date | Week 14 — **21 December 2026** |
| Companion files | `BIT30303_DSS_Model.xlsx`, `BIT30303_DSS_forReport.docx` / `.md` |
| Base case to design for | Weights **30 / 25 / 25 / 20**; **Min–Max** scoring; baseline **Route A**; **Route C recommended at 75.00/100** |
| Output to hand back | Figma file link + 6 exported PNGs (2×) + callout legend + screen-flow figure + captions for report |

> **Scope:** Static, labelled interface mock-ups only. No programming, no database, no functioning app. You may add optional Figma prototype links, but the screens themselves must stand alone as static images in the report.

---

## 1. What you must produce (checklist)

- [ ] **One Figma file:** `BIT30303_DSS_Mockups`
- [ ] **6 labelled screens** (desktop, 1440 × 1120 export frame = 1440 × 1024 app viewport + 96 px callout legend strip)
- [ ] Each screen has: `Screen N — Title`, a one-line purpose, numbered callout markers ①–⑥, and a legend explaining every callout
- [ ] Every screen has the **data disclaimer footer** (see Section 3.2)
- [ ] **Screen-flow page** showing the user journey across Screens 1–6
- [ ] **Exports:** 6 PNGs at 2× (e.g. `Screen1_Overview.png` … `Screen6_Recommendation_WhatIf.png`), 300-DPI-ready for Word insertion
- [ ] **Handover note:** one line per screen with figure caption + legend text for the report team
- [ ] Complete the usability checklist in Section 8 before sending

---

## 2. Golden numbers — use these EXACT values everywhere

All values below are the default base case from `BIT30303_DSS_Model.xlsx`. Do **not** copy the template's `Illustrative_Scores`; do **not** round fuel/passenger to 0.06 — use **0.06429 / 0.06528 / 0.06094**.

### 2.1 Criteria and weights
| Criterion | Metric | Direction | Weight |
|---|---|---|---:|
| Resource Efficiency | Fuel per passenger = Daily fuel ÷ Daily passengers (L/pax) | **Lower is better** ↓ | 30% |
| Passenger Demand | Estimated daily passengers (pax/day) | **Higher is better** ↑ | 25% |
| Accessibility | Population served (people) | **Higher is better** ↑ | 25% |
| Operating Cost | Operating cost per passenger = Operating cost ÷ Daily passengers (RM/pax) | **Lower is better** ↓ | 20% |
| **Total** | | | **100% ✓** |

### 2.2 Route raw data and derived metrics
| Metric | Route A | Route B | Route C |
|---|---:|---:|---:|
| Route colour (use consistently) | Amber `#ED7D31` | Blue `#4472C4` | Green `#70AD47` |
| Distance (km) | 18 | 22 | 20 |
| Bus stops | 12 | 16 | 14 |
| Population served (people) | 62,000 | 78,000 | 70,000 |
| Estimated daily passengers (pax/day) | 2,800 | 3,600 | 3,200 |
| Daily fuel (L/day) | 180 | 235 | 195 |
| Operating cost (RM/day) | 1,250 | 1,600 | 1,400 |
| **Fuel per passenger (L/pax)** ↓ | **0.06429** | **0.06528** | **0.06094** |
| **Cost per passenger (RM/pax)** ↓ | **0.44643** | **0.44444** | **0.43750** |
| Passengers per litre (pax/L) ↑ | 15.556 | 15.319 | 16.410 |
| Fuel per 1,000 passengers (L) ↓ | 64.286 | 65.278 | 60.938 |

### 2.3 Min–Max normalised scores (0–100; 100 = best)
| Criterion | Weight | Route A | Route B | Route C | Best |
|---|---:|---:|---:|---:|---|
| Resource Efficiency | 30% | 22.86 | 0.00 | 100.00 | Route C |
| Passenger Demand | 25% | 0.00 | 100.00 | 50.00 | Route B |
| Accessibility | 25% | 0.00 | 100.00 | 50.00 | Route B |
| Operating Cost | 20% | 0.00 | 22.22 | 100.00 | Route C |

### 2.4 Weighted totals and ranking
| Rank | Route | Weighted score (0–100) | Gap from best | Verdict |
|---|---|---:|---:|---|
| **1** | **Route C** | **75.00** | 0.00 | **RECOMMENDED** |
| 2 | Route B | 54.44 | −20.56 | Runner-up (coverage-focused) |
| 3 | Route A | 6.86 | −68.14 | Lowest-ranked |

Weighted contributions (if you show the breakdown): Route A = 6.86 from Resource Efficiency; Route B = 25.00 Demand + 25.00 Accessibility + 4.44 Cost; Route C = 30.00 Resource Efficiency + 12.50 Demand + 12.50 Accessibility + 20.00 Cost.

### 2.5 SDG 12.2 evidence — Route C vs baseline Route A (default)
| Indicator | Route A (baseline) | Route C | Change | % change | Assessment |
|---|---:|---:|---:|---:|---|
| Fuel per passenger (L/pax) — PRIMARY | 0.06429 | 0.06094 | −0.00335 | **−5.2%** | Improves (green ↓) |
| Cost per passenger (RM/pax) | 0.44643 | 0.43750 | −0.00893 | **−2.0%** | Improves (green ↓) |
| Daily passengers (pax/day) | 2,800 | 3,200 | +400 | **+14.3%** | Improves (green ↑) |
| Population served (people) | 62,000 | 70,000 | +8,000 | **+12.9%** | Improves (green ↑) |
| Total daily fuel (L/day) | 180 | 195 | +15 | **+8.3%** | Worsens (amber warning ↑) |
| Operating cost (RM/day) | 1,250 | 1,400 | +150 | **+12.0%** | Worsens (amber warning ↑) |
| Bus stops | 12 | 14 | +2 | +16.7% | Improves |
| Route distance (km) | 18 | 20 | +2 | +11.1% | Contextual |

### 2.6 Route C vs Route B (trade-off note for Screen 5/6)
- Total daily fuel: 235 → 195 L (**−17.0%**)
- Fuel per passenger: 0.06528 → 0.06094 L/pax (**−6.6%**)
- Operating cost: RM1,600 → RM1,400 (**−12.5%**)
- Cost per passenger: RM0.44444 → RM0.43750 (**−1.6%**)
- Daily passengers: 3,600 → 3,200 (**−11.1%**) — trade-off
- Population served: 78,000 → 70,000 (**−10.3%**) — trade-off

### 2.7 Scenario winners (for Screen 6 scenario table)
| Scenario | Weights R / D / A / C | Route A | Route B | Route C | Winner | Margin |
|---|---|---:|---:|---:|---|---:|
| Base case (brief default) | 30 / 25 / 25 / 20 | 6.86 | 54.44 | 75.00 | Route C | 20.56 |
| Equal weights | 25 / 25 / 25 / 25 | 5.71 | 55.56 | 75.00 | Route C | 19.44 |
| SDG / resource-efficiency priority | 45 / 15 / 20 / 20 | 10.29 | 39.44 | 82.50 | Route C | 43.06 |
| Operating-cost priority | 20 / 20 / 20 / 40 | 4.57 | 48.89 | 80.00 | Route C | 31.11 |
| Accessibility & demand priority | 15 / 30 / 35 / 20 | 3.43 | 69.44 | 67.50 | Route B | 1.94 |
| Demand-led priority | 10 / 50 / 20 / 20 | 2.29 | 74.44 | 65.00 | Route B | 9.44 |

### 2.8 Sensitivity curve data (for the line chart on Screen 6, if drawn)
Other weights allocated in base ratio (Demand : Accessibility : Cost = 25 : 25 : 20).

| Resource Efficiency weight | Route A | Route B | Route C | Leader |
|---:|---:|---:|---:|---|
| 0% | 0.00 | 77.78 | 64.29 | B |
| 5% | 1.14 | 73.89 | 66.07 | B |
| 10% | 2.29 | 70.00 | 67.86 | B |
| 15% | 3.43 | 66.11 | 69.64 | C |
| 20% | 4.57 | 62.22 | 71.43 | C |
| 25% | 5.71 | 58.33 | 73.21 | C |
| 30% | 6.86 | 54.44 | 75.00 | C |
| 35% | 8.00 | 50.56 | 76.79 | C |
| 40% | 9.14 | 46.67 | 78.57 | C |
| 45% | 10.29 | 42.78 | 80.36 | C |
| 50% | 11.43 | 38.89 | 82.14 | C |
| 55% | 12.57 | 35.00 | 83.93 | C |
| 60% | 13.71 | 31.11 | 85.71 | C |

**Crossover:** Route C overtakes Route B at Resource Efficiency weight **≈11.9%** (under base-proportional allocation). Mark this on the chart with a dotted vertical line and label: “Crossover ≈ 11.9%”.

**Robustness note:** Ratio-to-Best scoring (alternative method) puts **Route B narrowly first: 97.69 vs Route C 94.66**. Mention this small note on Screen 6 (and screen 5 optional): “Method check: Ratio-to-Best puts Route B narrowly ahead (97.69 vs 94.66) — disclosed limitation.”

### 2.9 Demographic summary (for Screen 1/2)
- 12 zones; total population **285,000**; total peak-hour passengers **113,000**; total schools **161**; total health facilities **106**; median age range **26–35 years** (average **30.3**).
- Top demand index: **Pasir Gudang 100.0** (14,000 pax; 35,000 pop; 20 schools; 15 health facilities), **Tebrau 85.7** (12,000), **Iskandar Puteri 80.0** (11,200), **Johor Jaya 72.9** (10,200), **Skudai 70.0** (9,800).
- Lowest: **Kempas 48.6** (6,800), **Taman Universiti 51.4** (7,200), **Bandar Baru UDA 53.6** (7,500).

Full zone table (use this if Screen 2 shows the data table):

| Zone | Population | Peak-Hour Passengers | Median Age | Schools | Health Facilities | Demand Index |
|---|---:|---:|---:|---:|---:|---:|
| Taman Universiti | 18,000 | 7,200 | 28 | 12 | 6 | 51.4 |
| Skudai | 25,000 | 9,800 | 30 | 15 | 8 | 70.0 |
| Larkin | 22,000 | 8,600 | 27 | 10 | 12 | 61.4 |
| Tampoi | 20,000 | 7,900 | 29 | 11 | 9 | 56.4 |
| Tebrau | 30,000 | 12,000 | 32 | 18 | 10 | 85.7 |
| Pasir Gudang | 35,000 | 14,000 | 31 | 20 | 15 | 100.0 |
| Permas Jaya | 21,000 | 8,300 | 34 | 12 | 7 | 59.3 |
| Kempas | 17,000 | 6,800 | 26 | 9 | 6 | 48.6 |
| Bukit Indah | 24,000 | 9,500 | 33 | 13 | 8 | 67.9 |
| Johor Jaya | 26,000 | 10,200 | 30 | 14 | 9 | 72.9 |
| Bandar Baru UDA | 19,000 | 7,500 | 35 | 11 | 6 | 53.6 |
| Iskandar Puteri | 28,000 | 11,200 | 29 | 16 | 10 | 80.0 |

---

## 3. Figma setup guide

### 3.1 File and pages
Create one Figma file named **`BIT30303_DSS_Mockups`** with these pages (in order):

1. `00 Cover & Guide` — project title, team names, date, base-case assumptions, screen list, callout legend convention
2. `01 Screen 1 Overview` … `06 Screen 6 Recommendation` — one page per screen
3. `07 Screen Flow` — journey diagram + arrows/connectors
4. `08 Components & Tokens` — colour styles, text styles, reusable components
5. `09 Report Handover` — export notes, figure captions, legend text, data-source statements

### 3.2 Frame and layout system
Use the same global frame on **every screen** so it looks like one product and is easy to label:

- **Figma frame name:** `Screen 1 — Problem Overview & Data Summary` etc.
- **Frame size:** **1440 × 1120 px** = 1440 × 1024 app viewport + **96 px legend strip at the bottom** (white, top border `#D9E2F3`, contains numbered callout legend + “Static mock-up — illustrative data” badge). Export the whole frame so the legend travels with the image.
- **App viewport structure:**
  - Top bar: 72 px high, white/navy border; left product name **“TransitDSS — Johor Public Transit Route Decision Support”**; right role chip **“City Planner”**; badge **“MOCK-UP”** (grey outline).
  - Left sidebar: 232–248 px wide; 6 nav items with numbered circles: `1 Overview`, `2 Demographics`, `3 Alternatives`, `4 Criteria & Scoring`, `5 SDG 12.2`, `6 Recommendation & What-if`; active item navy fill or light-blue highlight with bold navy text; inactive grey.
  - Main content: fill remaining width; 32 px padding; 24 px gaps; use Figma Auto Layout (Vertical/Horizontal) and a 12-column grid or 3/4-card rows.
  - Footer inside app viewport: 40–44 px high: “Data: illustrative BIT30303 SDG 12 course dataset (not official statistics) · Results are modelled estimates, not verified real-world SDG impact · Static mock-up”.
- **Spacing/sizing tokens:** base spacing 4 px; use 8/12/16/24/32; card radius 12–16 px; card border 1 px `#D9E2F3`; subtle shadow only if needed; body text 14–16 px; KPI numbers 30–36 px bold; screen title 28–32 px bold; section title 18–20 px bold; captions 12–13 px.
- **No tiny text:** everything should remain readable when the PNG is placed in the report at about 16–17 cm wide. When in doubt, reduce content, not font size below 12 px (app viewport); exported 2× still readable.

### 3.3 Colour and type tokens (make Figma styles / variables)
| Token | Hex | Use |
|---|---|---|
| Navy / primary | `#1F3864` | Header text, active nav, titles, callout circles |
| Mid blue / accent | `#2F5597` | Buttons, links, secondary headers |
| Light blue | `#D9E2F3` | Card borders, section strips, subtle fills |
| Page background | `#F5F7FB` | App background behind white cards |
| White | `#FFFFFF` | Cards, top bar |
| Route A | `#ED7D31` | Route A chips/bars/legend |
| Route B | `#4472C4` | Route B chips/bars/legend |
| Route C | `#70AD47` | Route C chips/bars/legend; highlight recommended |
| Positive / improve | `#375623` text on `#E2EFDA` fill | Improvement badges and recommended badge |
| Warning / trade-off | `#843C0C` text on `#FCE4D6` fill | Total fuel/cost increase, limitations |
| Neutral text | `#404040` | Body text; secondary `#6B6B6B` |

**Font:** Inter, Roboto or Arial (Figma default is fine). Always pair route colour with the route name text (never colour alone). Use ↑/↓ arrows plus “higher/lower is better” labels on criteria.

### 3.4 Build reusable components (saves time, looks consistent)
Create components on `08 Components & Tokens` and use instances on all screens:

- `App / Top Bar` and `App / Sidebar` with `Active` variant for each item
- `Badge / Route` variants A, B, C (colour + label)
- `Card / KPI` variants: neutral, positive (green), warning (amber), selected/recommended
- `Control / Weight Slider` (label, percent, value, direction note, help icon) — show 30% / 25% / 25% / 20% states
- `Callout` numbered circle 22–24 px diameter, navy fill `#1F3864`, white bold number; place near UI part and repeat the number in the legend strip
- `Button` primary/secondary/disabled, `Dropdown`, `Table row` (header/body/selected), `Footer / Disclaimer`
- `Chart / Horizontal bar` or simply draw bars as rectangles with value labels — no chart plugin is required

Figma practical tips:
- Build **Screen 1** first with components + auto layout; duplicate the frame 5 times and replace content. Keep layers named clearly (`Screen1 / TopBar`, `Screen1 / KPI-Population`, etc.).
- Use Figma **Variables** or local styles for colours; do not scatter raw hex values.
- Set PNG export in the Design panel: `1x` for preview, **`2x` or `3x` final** (report insertion). File names: `Screen1_Overview.png`, `Screen2_Demographics.png`, `Screen3_Alternatives.png`, `Screen4_Scoring.png`, `Screen5_SDG.png`, `Screen6_Recommendation_WhatIf.png`, `ScreenFlow.png`.
- Optional: link frames with Prototype “On click” connections for a nice live demo, but ensure every static frame still has all annotations/legend baked in.

### 3.5 Callout labelling convention (important for the rubric)
On each screen:
1. Put small numbered circles ①–⑥ directly beside the relevant UI element.
2. In the 96 px legend strip at the bottom, repeat each number with a short description, e.g. `① Decision question · ② KPI summary · ③ Baseline chip · ④ Data source & disclaimer · ⑤ Top-demand zone chart · ⑥ Continue button`.
3. Top-left of the app viewport shows the screen title and purpose line.
4. The report team will crop/export the full frame including legend — do not place callouts outside the frame.

---

## 4. Screen-by-screen specifications

> **Copy rule:** use the wording below where helpful, but keep all numbers/labels exactly consistent with Section 2.

### Screen 1 — Problem Overview & Data Summary
- **Frame name:** `Screen 1 — Problem Overview & Data Summary`
- **Purpose (subtitle):** “Understand the route decision problem and the illustrative dataset behind it.”
- **Layout (top → bottom, left → right):**
  1. **Decision question card** (full width, accent left border): “Which bus route alternative — Route A, Route B or Route C — best balances resource efficiency, passenger demand, accessibility and operating cost for sustainable public transit (SDG 12.2)?”
  2. **KPI card row (4–5 cards):** `12 zones` · `285,000 population` · `113,000 peak-hour passengers` · `3 route alternatives` · `Baseline: Route A (current/standard service)`
  3. **Two-column area:**
     - Left: “What this DSS does” card — 3 short bullets: compare 3 routes; transparent weighted scoring; SDG 12.2 evidence vs baseline.
     - Right: Mini horizontal bar chart “Top 5 zones by passenger-demand index”: Pasir Gudang 100.0, Tebrau 85.7, Iskandar Puteri 80.0, Johor Jaya 72.9, Skudai 70.0. Label values at bar ends.
  4. **Data source & limitations panel** (amber/neutral small card): “Source: BIT30303 SDG 12 dataset template — illustrative/synthetic data, not official statistics. Assumptions: demand within capacity; fuel-only proxy; 3 routes/4 criteria. Modelled estimates only.”
  5. **Buttons:** Primary “Analyse demand →” (to Screen 2), secondary “View assumptions” (static).
- **Callouts / legend:** ① Decision question · ② KPI strip / baseline · ③ DSS purpose · ④ Top-demand zones chart · ⑤ Data source & limitations · ⑥ Continue button.
- **Extra:** Put the synthetic-data disclaimer in the footer as well. Do not show a login page or real-time data widgets.

### Screen 2 — Demographic & Passenger-Demand Analysis
- **Frame name:** `Screen 2 — Demographic & Passenger-Demand Analysis`
- **Purpose:** “Explore the 12-zone population, passenger demand and social-infrastructure context.”
- **Layout:**
  1. **Filter bar:** `Zone: All zones ▾` · `Sort: Demand index ↓` · search field placeholder `Search zone…` (static UI).
  2. **Summary stat strip:** `Total population 285,000` · `Peak-hour passengers 113,000` · `Schools 161` · `Health facilities 106` · `Average median age 30.3`.
  3. **Main grid:**
     - Left (~55%): Zone table with columns Zone / Population / Peak-Hour Passengers / Median Age / Schools / Health Facilities / Demand Index. Show all 12 zones using compact rows (or top 8 + “+4 more” row is acceptable, but full table is better for completeness). Highlight top 3 zones with a light green/blue tag or bold demand index.
     - Right (~45%): Horizontal bar chart “Passenger-demand index by zone (0–100)” with all 12 zones or top 8; label values; highlight top 3.
  4. **Insight callout card:** “Pasir Gudang has the highest demand (index 100.0; 14,000 peak-hour passengers). Tebrau (85.7) and Iskandar Puteri (80.0) follow. Kempas has the lowest demand (48.6; 6,800).”
  5. **Buttons:** Secondary “← Overview”; primary “Compare routes →”.
- **Callouts / legend:** ① Filters & sort · ② Summary statistics · ③ Zone data table · ④ Demand-index chart · 5 Key insight · ⑥ Next button.

### Screen 3 — Route Alternatives & Comparison
- **Frame name:** `Screen 3 — Route Alternatives & Comparison`
- **Purpose:** “Compare the three route alternatives on raw and derived performance indicators.”
- **Layout:**
  1. **Three route cards across the top** (consistently coloured, bold route badge):
     - **Route A (amber):** 18 km · 12 stops · 2,800 pax/day · 62,000 population · 180 L/day · RM1,250/day
     - **Route B (blue):** 22 km · 16 stops · 3,600 pax/day · 78,000 population · 235 L/day · RM1,600/day
     - **Route C (green):** 20 km · 14 stops · 3,200 pax/day · 70,000 population · 195 L/day · RM1,400/day
  2. **Comparison table** (lower is better / higher is better shown with ↓/↑ badges in headers):
     | Metric | Route A | Route B | Route C |
     |---|---:|---:|---:|
     | Fuel per passenger (L/pax) ↓ | 0.06429 | 0.06528 | **0.06094** |
     | Cost per passenger (RM/pax) ↓ | 0.44643 | 0.44444 | **0.43750** |
     | Passengers per litre (pax/L) ↑ | 15.556 | 15.319 | **16.410** |
     | Daily passengers (pax/day) ↑ | 2,800 | 3,600 | 3,200 |
     | Population served (people) ↑ | 62,000 | 78,000 | 70,000 |
  3. **Charts area:** two mini bar charts side by side — “Fuel per passenger (L/pax) — lower is better” and “Cost per passenger (RM/pax) — lower is better” (values labeled, Route C green highlight).
  4. **Direction note:** “Cost/efficiency criteria: lower is better ↓. Demand/accessibility criteria: higher is better ↑.”
  5. **Buttons:** secondary “← Demographics”; primary “Set criteria & weights →”.
- **Callouts / legend:** ① Route summary cards · ② Comparison table · ③ Direction indicators · ④ Efficiency/cost charts · ⑤ Direction note · ⑥ Proceed to scoring.

### Screen 4 — Criteria, Weights, Scores & Ranking
- **Frame name:** `Screen 4 — Criteria, Weights, Scores & Ranking`
- **Purpose:** “Set criteria weights, inspect normalised scores, and see the transparent weighted ranking.”
- **Layout:**
  1. **Weight controls row (4 cards with sliders/inputs):**
     - Resource Efficiency **30%** — “Fuel per passenger ↓ lower is better”
     - Passenger Demand **25%** — “Daily passengers ↑ higher is better”
     - Accessibility **25%** — “Population served ↑ higher is better”
     - Operating Cost **20%** — “Cost per passenger ↓ lower is better”
     - Green validation chip: `Total = 100% ✓` and small button `Reset weights`.
  2. **Scoring table** (normalised Min–Max scores 0–100):
     | Criterion | Weight | Route A | Route B | Route C |
     |---|---:|---:|---:|---:|
     | Resource Efficiency | 30% | 22.86 | 0.00 | **100.00** |
     | Passenger Demand | 25% | 0.00 | **100.00** | 50.00 |
     | Accessibility | 25% | 0.00 | **100.00** | 50.00 |
     | Operating Cost | 20% | 0.00 | 22.22 | **100.00** |
  3. **Weighted score & ranking cards** (3 cards in a row):
     - #1 **Route C** — **75.00** — green `RECOMMENDED` badge
     - #2 Route B — 54.44 — `Runner-up`
     - #3 Route A — 6.86
     Add a horizontal stacked bar or small chart showing weighted contributions if space allows (Route C = 30.00 + 12.50 + 12.50 + 20.00; Route B = 0 + 25.00 + 25.00 + 4.44; Route A = 6.86 + 0 + 0 + 0).
  4. **Formula/help card:** “Min–Max normalisation (0–100; 100 = best): Lower is better → (Max − Value) ÷ (Max − Min) × 100. Higher is better → (Value − Min) ÷ (Max − Min) × 100. Weighted total = Σ(weight × score).”
  5. **Buttons:** secondary “← Routes”; primary “View SDG 12.2 evaluation →”.
- **Callouts / legend:** ① Weight inputs & 100% check · ② Criteria/direction · ③ Normalised score table · ④ Weighted scores & ranking · ⑤ Recommendation badge · ⑥ Formula & next button.

### Screen 5 — Resource-Efficiency & SDG 12.2 Evaluation
- **Frame name:** `Screen 5 — Resource-Efficiency & SDG 12.2 Evaluation`
- **Purpose:** “Evaluate the recommended route against the baseline using SDG 12.2 resource-efficiency indicators and honest trade-offs.”
- **Layout:**
  1. **Header/banner:** “SDG 12.2 — Responsible Consumption & Production” + target quote: “By 2030, achieve the sustainable management and efficient use of natural resources.” Badge: “SDG 12.2”.
  2. **Comparison selector bar:** `Baseline: Route A ▾` → `Recommended: Route C` (display as non-editable linked card; note “Baseline selectable in real DSS; shown static for mock-up”).
  3. **KPI comparison cards (4 primary + 2 trade-off cards):**
     - Fuel per passenger: `0.06429 → 0.06094 L/pax` · **−5.2% ✓ improvement** (green)
     - Cost per passenger: `RM0.44643 → RM0.43750 /pax` · **−2.0% ✓ improvement** (green)
     - Daily passengers: `2,800 → 3,200 pax/day` · **+14.3% ✓** (green)
     - Population served: `62,000 → 70,000` · **+12.9% ✓** (green)
     - Trade-off — Total daily fuel: `180 → 195 L/day` · **+8.3% ⚠** (amber)
     - Trade-off — Operating cost: `RM1,250 → RM1,400/day` · **+12.0% ⚠** (amber)
  4. **Chart:** “Fuel per passenger (L/pax) — lower is better”: bars for A 0.06429, B 0.06528, C 0.06094; highlight Route C green; annotate “−5.2% vs Route A” and “−6.6% vs Route B”.
  5. **Trade-offs & limitations panel** (small text/list): “Vs Route B: −17.0% total fuel, −6.6% fuel/pax, −12.5% operating cost, but −11.1% daily passengers and −10.3% population served. Dataset is illustrative/synthetic; no capacity, timetable, electricity/emissions data. Modelled estimate, not verified real-world SDG impact.”
  6. **Footnote/buttons:** disclaimer in footer; secondary “← Scoring”; primary “See recommendation & what-if →”.
- **Callouts / legend:** ① SDG target badge · ② Baseline → recommended selector · ③ Improvement KPIs · ④ Trade-off warnings · ⑤ Fuel/pax chart · ⑥ Limitations & disclaimer.

### Screen 6 — Recommendation & What-if / Scenario Comparison
- **Frame name:** `Screen 6 — Recommendation & What-if Scenario Comparison`
- **Purpose:** “Understand the recommendation, its trade-offs, and how ranking changes with weights.”
- **Layout:**
  1. **Recommendation hero card** (green accent, full width):
     - “Recommended alternative: **Route C** — Weighted Score **75.00 / 100** — Rank 1”
     - Why: “Lowest fuel per passenger (0.06094 L/pax; −5.2% vs Route A) · Lowest cost per passenger (RM0.43750; −2.0% vs Route A) · Balanced coverage (3,200 pax/day; 70,000 population served)”.
     - Trade-offs: “Vs Route A: total daily fuel +8.3%, operating cost +12.0% · Vs Route B: 11.1% fewer daily passengers, 10.3% less population served; total fuel −17.0%.”
  2. **Scenario comparison table** (6 rows from Section 2.7) with columns Scenario / Weights / Route A / Route B / Route C / Winner; highlight winner in green (Route C rows) or blue for Route B wins; show margin.
  3. **What-if controls card:** four weight sliders showing current base state 30/25/25/20 and sum check 100%; buttons “Reset to base weights” and “Run scenario” (static/affordance).
  4. **Sensitivity chart** (line chart from Section 2.8): Resource Efficiency weight x-axis 0–60%, y-axis score 0–90; lines A amber, B blue, C green; vertical dotted line at **≈11.9%** labelled “Crossover: Route C overtakes Route B”; annotate “C wins 4/6 weight scenarios; B wins when accessibility & demand are prioritised”.
  5. **Robustness note** (small neutral box): “Method check: Ratio-to-Best normalisation ranks Route B narrowly first (97.69 vs C 94.66; A 87.35) — disclosed limitation; Min–Max is the stated primary method.”
  6. **Bottom actions:** “Export summary (mock-up)”, audit line “Model v1.0 · weights 30/25/25/20 · data: BIT30303 illustrative dataset · last updated [date]”.
- **Callouts / legend:** ① Recommendation & score · ② Why C + trade-offs · ③ Scenario table · ④ Weight controls · ⑤ Sensitivity chart / crossover · ⑥ Robustness note & export/audit.

---

## 5. Screen-flow page (Figma page `07 Screen Flow`)

Create a clean flow page with six numbered cards/screens and arrows:

```text
[Screen 1: Problem Overview & Data Summary]
                    ↓
[Screen 2: Demographic & Passenger-Demand Analysis]
                    ↓
[Screen 3: Route Alternatives & Comparison]
                    ↓
[Screen 4: Criteria, Weights, Scores & Ranking] <----------+
                    ↓                                     |
[Screen 5: Resource-Efficiency & SDG 12.2 Evaluation]     |
                    ↓                                     |
[Screen 6: Recommendation & Scenario / What-if] ——————————+
                    ↓
           Export summary (mock-up)
Sidebar: direct navigation to any screen; Back/Next buttons follow the numbered flow.
```

Add a caption ready for the report: “Figure X: DSS screen flow showing the planner’s journey from problem overview to recommendation, with iteration between scoring and what-if analysis.” Show a user-role chip “City Planner” on the flow page. Also include a small note: “Static mock-ups; no live database/application is implied.”

---

## 6. Screen copy blocks (ready to paste)

**Header (same on every screen):**
> TransitDSS — Johor Public Transit Route Decision Support  
> City Planner · MOCK-UP · Static interface concept

**Footer (same on every screen):**
> Data: illustrative BIT30303 SDG 12 course dataset (not official statistics) · Results are modelled estimates, not verified real-world SDG impact · Static mock-up

**Callout legend strip (bottom 96 px):**
> ① Decision question · ② KPI summary · ③ Baseline & assumptions · ④ Chart · ⑤ Insight/limitation · ⑥ Next step

(Adjust wording per screen but keep all 6 callout numbers meaningful.)

**Recommendation badge:** `RECOMMENDED — Rank 1` (green fill #E2EFDA, text #375623)  
**Warning badge:** `TRADE-OFF` (amber fill #FCE4D6, text #843C0C)  
**Direction chips:** `↓ lower is better` / `↑ higher is better`

---

## 7. Data-viz rules (no chart plugin needed)

- Route colours always: **A amber #ED7D31, B blue #4472C4, C green #70AD47**. Highlight recommended Route C with a thicker bar/green fill and a small “Recommended” tag; do not rely on colour alone.
- Label values directly on bars (e.g., `0.06094`, `75.00`); include units in the chart title/axis, e.g., “Fuel per passenger (L/pax) — lower is better”.
- Do **not** draw a 3D/pie chart. Use horizontal bars for comparisons, card KPIs for changes, line chart for sensitivity.
- For score bars, y-axis 0–100; for sensitivity chart, x-axis 0%–60% (mark 30% base, 11.9% crossover) and y-axis 0–90.
- Use exact values from Section 2, not rounded 0.06/0.45 or the template's illustrative scores.
- If using icon graphics, use simple labelled shapes/icons with alt labels; avoid stock photos/watermarks.

---

## 8. Usability checklist — tick every item before export

| # | Check | Evidence on screen |
|---|---|---|
| 1 | Every screen has number, title and one-line purpose | Top-left of app viewport |
| 2 | Numbered callouts ①–⑥ + legend strip inside exported frame | Bottom 96 px strip |
| 3 | Consistent global frame/nav on all 6 screens | Top bar, sidebar, footer |
| 4 | Units and scoring direction shown | `↓ lower is better`, `↑ higher is better`, `L/pax`, `RM/pax`, `%` |
| 5 | Weight-sum validation shown on Screen 4/6 | `Total = 100% ✓` green chip |
| 6 | Clear hierarchy, readable sizes, generous space | KPI numbers large; no cramped text below 12 px |
| 7 | Model logic explained (not just results) | Formula card on Screen 4; baseline/indicator definitions on Screen 5 |
| 8 | Recommendation with justification + trade-offs | Screen 6 hero card with reasons and amber trade-off notes |
| 9 | Honest disclaimers on every screen | Footer + Screen 1/5/6 panels |
| 10 | Interaction states shown (static) | Active nav, selected route, hover/selected button, success toast in Screen 6 |
| 11 | Accessibility | Contrast ≥4.5:1 body text; route color paired with text; all icons labelled |
| 12 | Report-ready exports | 2× PNG, correct file names, captions/legend supplied to report team |

---

## 9. Export and handover to Report Team

- Export the 6 frames as **PNG 2×** into shared folder `Mockups/Final/`.
- File names: `Screen1_Overview.png`, `Screen2_Demographics.png`, `Screen3_Alternatives.png`, `Screen4_Scoring.png`, `Screen5_SDG.png`, `Screen6_Recommendation_WhatIf.png`, plus `ScreenFlow.png`.
- Provide caption + legend for each figure in `Mockups/Final/README_mockup_handover.md`:
  - Example: “Figure 4: DSS Screen 1 — Problem Overview & Data Summary. Callouts: ① Decision question; ② KPI strip; ③ DSS purpose; ④ Top-demand zones; ⑤ Data source/limitations; ⑥ Continue action. Source: authors’ mock-up; data from BIT30303 illustrative dataset template.”
- Coordinate with report team on final figure numbering and page placement — suggested mapping: Figure 4(a)–(f) or Figures 4–9 (Screen 1–6), flow page as a separate Figure.
- Include a short note in the handover: “All screens use base-case weights 30/25/25/20, Min–Max scoring, baseline Route A and Route C recommendation. If the report team adopts changed weights, update the numbers and re-export.”
- Final QC: export check, spelling check (“Resource Efficiency”, “Accessibility”, “Operating Cost”, “Passenger Demand”), no lorem ipsum, no placeholder `[Insert]` text, no clipped text/overflow, no typo in “SDG 12.2”.

**Deadline plan:** screens 1–3 drafted by **16 Dec**, all 6 + flow complete by **17–18 Dec**, report team review and export fixes by **19 Dec**, final PNG handover **19–20 Dec**.

---

## 10. Do / Don't

**Do:** use exact values from this brief; keep one consistent frame; show callout numbers and legend; show units/directions; show formula transparency; show trade-offs and data caveats; use static states; label all screens as mock-ups.

**Don't:** copy `Illustrative_Scores`; use rounded template metrics (0.06/0.45); claim verified real-world SDG impact; invent login/database/live GPS/tracking/RM-cost savings not in data; hide the +8.3% fuel / +12.0% cost trade-off or the Ratio-to-Best caveat; use tiny text; add screens beyond scope (route scheduling, payment, driver app, etc.).

*Questions or number changes: check `BIT30303_DSS_Model.xlsx` → `Results_Summary` and `BIT30303_DSS_Handover.md` Sections 6 and 10.*
