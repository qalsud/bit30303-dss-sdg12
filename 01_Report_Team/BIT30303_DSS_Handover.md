# BIT30303 Decision Support System — Public Transit Route DSS Handover Pack

**SDG 12.2 — Model Results, Report Guide & Mock-up Specifications**

| Item | Detail |
|---|---|
| **Course** | BIT30303 Decision Support System, Faculty of Computer Science and Information Technology, UTHM |
| **Project** | DSS Design and Decision Analysis for Sustainable Public Transit — SDG 12.2 |
| **Group size / structure** | 10 students in 4 working groups (Report 3, Spreadsheet Model 3, Mock-ups/Design 2, Results/SDG/Presentation 2) |
| **Due date** | Week 14 — 21 December 2026 |
| **Prepared** | 15 December 2026 |
| **Primary recommendation** | Route C — Weighted Score 75.00/100 (base weights 30/25/25/20, Min–Max normalisation) |
| **Runner-up** | Route B — 54.44/100 (coverage-focused alternative) |
| **Companion workbook** | BIT30303_DSS_Model.xlsx (9 sheets, live formulas, charts) |
| **Companion files** | BIT30303_DSS_forReport.docx / BIT30303_DSS_Handover.md |

---

This handover pack explains the completed spreadsheet decision model and provides everything the **Report Team** and **Mock-up Team** (plus the Presentation Team) need to produce their deliverables consistently. All numbers in this pack are generated from, and match, the companion workbook **BIT30303_DSS_Model.xlsx** under the default base weights of 30% / 25% / 25% / 20% and Min–Max scoring.

## 1. Executive Summary

The project designs a Decision Support System (DSS) concept for comparing public bus route alternatives (Route A, Route B and Route C) in Johor, aligned with **SDG 12.2** (efficient use of natural resources). No programming or functional application is required: the deliverables are a working spreadsheet decision model, static interface mock-ups, a 10–15 page AITCS-format report, slides and a video pitch.

Under the default criteria weights and Min–Max weighted scoring, **Route C is the primary recommendation with 75.0/100**, ahead of Route B (54.44) and Route A (6.86). Route C has the lowest fuel use per passenger (0.06094 L/pax) and the lowest operating cost per passenger (RM0.4375), while serving 3,200 daily passengers and 70,000 residents.

**Table 1.1 — Headline model result (base weights 30/25/25/20, Min–Max, 0–100)**

| Route | Weighted Score | Rank | Fuel per Passenger | Cost per Passenger | Daily Passengers | Population Served | Verdict |
|---|---|---|---|---|---|---|---|
| Route C | 75.00 | 1 | 0.06094 L/pax | RM0.4375 | 3,200 | 70,000 | Recommended |
| Route B | 54.44 | 2 | 0.06528 L/pax | RM0.4444 | 3,600 | 78,000 | Runner-up (coverage-focused) |
| Route A | 6.86 | 3 | 0.06429 L/pax | RM0.4464 | 2,800 | 62,000 | Lowest-ranked |

- **Why Route C wins:** best Resource Efficiency score (100/100) and best Operating Cost score (100/100), with solid Passenger Demand (50) and Accessibility (50). It is the only alternative that scores best on both efficiency and cost.
- **SDG 12.2 evidence (Route C vs baseline Route A):** fuel per passenger falls 5.2% (0.06429 → 0.06094 L/pax, −0.00335 L/pax); cost per passenger falls 2.0% (RM0.4464 → RM0.4375); daily passengers rise 14.3% (2,800 → 3,200); population served rises 12.9% (62,000 → 70,000).
- **Trade-off vs Route A:** total daily fuel rises 8.3% (180 → 195 L) and total operating cost rises 12.0% (RM1,250 → RM1,400). The SDG 12.2 gain is improved efficiency per passenger, not an absolute fuel reduction. State this honestly.
- **Trade-off vs Route B:** Route C cuts total daily fuel 17.0% (235 → 195 L), fuel per passenger 6.6%, total operating cost 12.5% and cost per passenger 1.6%, but serves 11.1% fewer daily passengers (3,200 vs 3,600) and 10.3% less population (70,000 vs 78,000).
- **Robustness:** Route C wins 4 of 6 weight scenarios (base, equal, SDG/resource-priority, cost-priority). Route B wins 2 scenarios where accessibility/demand dominate (69.44 vs 67.50) or demand is heavily prioritised (74.44 vs 65.00). Under the base-proportional sensitivity, Route C stays first while the Resource Efficiency weight is at least about 11.9%.
- **Method caveat:** an alternative Ratio-to-Best normalisation puts Route B narrowly first (97.69 vs Route C 94.66). Report and presentation must disclose this as a limitation while justifying Min–Max as the primary method. See Section 5.6 and workbook sheet Method_Check.
- **Data honesty:** the dataset is the illustrative/synthetic dataset supplied in the BIT30303 Excel template, not official Johor statistics. Label it as synthetic/illustrative and never claim verified real-world SDG impact.

**Quick reading guide:** Report team → Sections 3–7 for data/results/SDG numbers, Section 9 for report mapping and references guidance, Section 11 for pitch notes; Mock-up team → Sections 6 and 10 for screen-by-screen specs and exact values; Presentation team → Sections 1, 7, 11 and Appendix C.

## 2. Assignment Context, Requirements and Marking

### 2.1 Project in one paragraph

The assignment (BIT30303 Decision Support System, Faculty of Computer Science and Information Technology, UTHM) asks groups to design and evaluate a DSS concept that supports evidence-based public transit route decisions and explains how the recommended alternative contributes to SDG 12.2 through efficient use of transport resources. The project is a group assignment (maximum 10 students), due in **Week 14: 21 December 2026**, worth **90 marks**.

### 2.2 What is and is not required

- **Required:** interface mock-ups (static screens acceptable) and a working spreadsheet decision model with live formulas, weights, scoring, ranking and what-if analysis.
- **Not required:** programming, a fully functional software prototype, a database, or an executable application.
- **Deliverables:** (I) 10–15 page AITCS report including references; (II) labelled DSS interface mock-ups; (III) spreadsheet model; (IV) presentation slides; (V) video presentation pitch URL.

### 2.3 Mark allocation (90 marks; 20% of course)

**Table 2.1 — Assessment breakdown from the rubric**

| Component | Marks | Breakdown |
|---|---|---|
| Report (AITCS paper format) | 40 | AITCS format 2; Abstract 3; Keywords 1; Introduction 2; Related Work 4; Methodology (Simon Model) 4; Analysis & Design 8; Results/comparison/recommendation 10; SDG 12.2 evaluation 2; Conclusion 2; References 2. |
| Prototype / DSS design and decision analysis | 40 | Interface mock-ups & usability 8; spreadsheet formulas work 6; weights & scoring 6; comparison & interpretation of alternatives 10; SDG 12.2 evaluation & resource-efficiency indicators 6; scenario/what-if analysis & recommendation 4. |
| Presentation pitch | 10 | Clear explanation & appearance 4; team participation — voice of all members 4; communication & teamwork 2. |

**Rubric constraints to obey:** Related Work must use **2020–2025** sources and References must be **2021–2026** with a minimum of 7 in-text citations; no blogs, YouTube, Wikipedia, Facebook, Twitter or forums. The AITCS template specifies A4, 1-inch margins, Times New Roman 11, numbered headings, justified paragraphs, 70–150 word abstract, IEEE `[1]` citation style, table/figure caption styles, and all tables/figures referenced in text. Methodology must explicitly use the **Simon Model**; Analysis & Design should include a flowchart, decision tree, influence diagram, AHP/production rules or similar.

## 3. Dataset and Data Preparation

### 3.1 Source, status and honesty statement

The dataset comes from the course-provided workbook **3bit30303_sdg12_dataset_template.xlsx** (sheets: `Demographic_Data`, `Route_Alternatives`, `Decision_Model_Template`, `Illustrative_Scores`). It contains 12 Johor zones and 3 route alternatives. It is an **illustrative/synthetic teaching dataset**; no official source or collection methodology is supplied with it. Therefore:

- State in the report: “The analysis uses the illustrative dataset provided in the BIT30303 SDG 12 dataset template; it is treated as synthetic/illustrative data and not as official Johor transport statistics.”
- Do not invent a government source, survey or real-world dates for these numbers.
- Do not claim the project delivers verified real-world SDG 12.2 impact. Use wording such as “modelled estimate”, “illustrative evidence”, “indicates potential”.
- If the group later adds a new route or extra data, clearly document the added values as synthetic extensions and how they were derived.

### 3.2 Demographic data (12 zones)

**Table 3.1 — Demographic and passenger-demand data (source: BIT30303 SDG 12 dataset template)**

| Zone | Population | Peak-Hour Passengers | Median Age | Schools | Health Facilities | Demand Index |
|---|---|---|---|---|---|---|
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

- **Totals:** population = **285,000**; peak-hour passengers = **113,000**; schools = **161**; health facilities = **106**; median age range = **26–35 years** (average 30.3 years).
- **Highest demand:** Pasir Gudang (index 100.0; 14,000 peak-hour passengers; 35,000 population; 20 schools; 15 health facilities). Tebrau is second (85.7; 12,000), Iskandar Puteri third (80.0; 11,200).
- **Lowest demand:** Kempas (index 48.6; 6,800 peak-hour passengers), followed by Taman Universiti (51.4; 7,200) and Bandar Baru UDA (53.6; 7,500).
- **Formula check:** Passenger_Demand_Index = Peak_Hour_Passengers ÷ 14,000 × 100, verified by live formula column H in the `Demographic_Data` sheet.

### 3.3 Route alternatives and derived metrics

**Table 3.2 — Route raw data and live derived metrics (exact formula values)**

| Route | Distance (km) | Bus Stops | Population Served | Daily Passengers | Daily Fuel (L) | Operating Cost (RM/day) | Fuel per Passenger (L/pax) | Cost per Passenger (RM/pax) | Passengers per Litre (pax/L) |
|---|---|---|---|---|---|---|---|---|---|
| Route A | 18 | 12 | 62,000 | 2,800 | 180 | 1,250 | 0.06429 | 0.44643 | 15.556 |
| Route B | 22 | 16 | 78,000 | 3,600 | 235 | 1,600 | 0.06528 | 0.44444 | 15.319 |
| Route C | 20 | 14 | 70,000 | 3,200 | 195 | 1,400 | 0.06094 | 0.43750 | 16.410 |

**Derived formula definitions (used consistently in Excel and report):**

- Fuel per passenger (L/pax) = Daily_Fuel_Liters ÷ Estimated_Daily_Passengers.
- Cost per passenger (RM/pax) = Operating_Cost_RM ÷ Estimated_Daily_Passengers.
- Passengers per litre (pax/L) = Estimated_Daily_Passengers ÷ Daily_Fuel_Liters.
- Fuel per 1,000 passengers (L) = Fuel per passenger × 1,000 (shown on `SDG_Indicators` sheet for readability).

**Important:** the template’s displayed values for Fuel_per_Passenger_L (A 0.064, B 0.065, C 0.061) and Cost_per_Passenger_RM (A 0.45, B 0.44, C 0.44) are rounded. The model calculates from raw totals, so exact values are 0.06429 / 0.06528 / 0.06094 and RM0.44643 / RM0.44444 / RM0.43750. Note that Route C has the lowest cost per passenger; Route B and C only appeared tied in the template because of rounding.

### 3.4 Do NOT use the template’s Illustrative_Scores

The `Illustrative_Scores` sheet is an example layout only and **contradicts the raw data**. Examples: it gives Route A the highest Resource Efficiency score (90) although Route A’s fuel per passenger (0.06429) is worse than Route C’s (0.06094), and gives Route A the highest Operating Cost score (88) although Route A has the **highest** cost per passenger (RM0.44643 vs RM0.43750). Copying those scores would invalidate the model. The workbook therefore derives every score from the raw route data using explicit formulas and states the scoring direction.

### 3.5 Data limitations to state in the report

- Illustrative/synthetic dataset; no official citation or real collection year provided.
- No vehicle capacity or occupancy/load-factor data, so “higher passenger demand is better” assumes capacity is adequate; the brief notes that excessively high or low occupancy can both be problematic.
- No timetable, headway, trips per day, route-to-zone mapping, or passenger-km data; route distance is included as context only.
- No distinction between fuel and electricity (no kWh or emissions factors), no life-cycle assessment, and no detailed operating-cost breakdown (fuel vs labour vs maintenance).
- Only three route alternatives and four criteria — enough for the assignment minimum (at least 3 alternatives) but limits generalisation.

## 4. Decision Problem, Users, Criteria and Decision Model

### 4.1 Decision statement

**Decision question:** Which of three proposed bus route alternatives (A, B, C) should city planners select to improve public transit service while balancing resource efficiency (fuel per passenger), passenger demand, accessibility/coverage, and operating cost under SDG 12.2?

**Scope:** three routes serving the 12-zone Johor study area; decision support only (static mock-ups and spreadsheet model), not detailed route scheduling, engineering design or costing audit.

### 4.2 Intended users and stakeholders

**Table 4.1 — Intended users, information needs and main mock-up screen**

| User / stakeholder | What they need from the DSS | Main screen |
|---|---|---|
| City / transport planner (primary user) | Compare route alternatives transparently and justify a recommendation to decision-makers. | Screens 1–6 (overview → recommendation) |
| Transit operations manager | See daily passengers, route distance, stops, fuel and operating cost implications. | Screen 3 (alternatives) and Screen 5 (SDG) |
| Sustainability / SDG officer | Check fuel per passenger and other resource-efficiency indicators against a baseline. | Screen 5 (SDG 12.2 evaluation) |
| Finance / budget officer | Understand cost per passenger and total daily operating cost trade-offs. | Screen 3 and Screen 5 |
| Community / passenger representatives | See coverage (population served, stops) and equity trade-offs. | Screen 2 (demographics) and Screen 6 (recommendation trade-offs) |

### 4.3 Alternatives

**Table 4.2 — Alternatives at a glance**

| Alternative | Profile from data | Main advantage | Main disadvantage |
|---|---|---|---|
| Route A | Shortest distance (18 km), 12 stops, lowest passengers (2,800), lowest population served (62,000), lowest total fuel (180 L) and total cost (RM1,250). | Lowest absolute fuel and operating cost. | Weakest demand, accessibility and cost per passenger; worst fuel per passenger except B. |
| Route B | Longest (22 km), 16 stops, highest passengers (3,600), highest population served (78,000), highest total fuel (235 L) and cost (RM1,600). | Strongest passenger demand and accessibility. | Highest fuel per passenger (0.06528 L) and highest total resource use/cost. |
| Route C | 20 km, 14 stops, 3,200 passengers, 70,000 population served, 195 L fuel, RM1,400 operating cost. | Lowest fuel per passenger (0.06094 L) and lowest cost per passenger (RM0.4375); balanced coverage. | Total daily fuel +8.3% and total cost +12.0% vs Route A; coverage lower than Route B. |

### 4.4 Criteria, weights and scoring direction

**Table 4.3 — Criteria, weights, direction and justification**

| Criterion | Metric and derivation | Direction | Weight | Justification |
|---|---|---|---|---|
| Resource Efficiency | Fuel per passenger = Daily fuel ÷ Daily passengers (L/pax) | Lower is better | 30% | Directly reflects efficient use of transport resources (SDG 12.2 core objective); given the highest weight. |
| Passenger Demand | Estimated daily passengers (pax/day) | Higher is better | 25% | Route should respond to demand and avoid low service; assumes capacity adequate (overcrowding limitation stated). |
| Accessibility | Population served (people); bus stops shown as supporting indicator | Higher is better | 25% | Service coverage for communities; social sustainability/equity dimension. |
| Operating Cost | Operating cost per passenger = Operating cost ÷ Daily passengers (RM/pax) | Lower is better | 20% | Financial sustainability constraint; weighted lowest because cost is a constraint rather than the primary SDG aim. |

Weights are the assignment brief’s illustrative starting values (30/25/25/20). The report must justify them; the workbook’s `Scenarios` sheet shows how ranking changes when weights are altered. Always state direction consistently: resource efficiency and operating cost are cost-type criteria (lower is better); demand and accessibility are benefit-type criteria (higher is better).

### 4.5 Scoring method: Min–Max normalisation and weighted sum

Raw criteria are in different units (L/pax, passengers/day, people, RM/pax), so they must be normalised to a common 0–100 scale before weighting. The primary model uses **Min–Max normalisation**:

```text
For a benefit criterion (higher is better):
    Score = (Value − Min) / (Max − Min) × 100
For a cost criterion (lower is better):
    Score = (Max − Value) / (Max − Min) × 100
If Max = Min (all alternatives tie), Score = 100.

Weighted total:
    Total_weighted_score = Σ (Weight_i × Score_i)
    Rank = descending order of total weighted score (RANK(..., 0))
```

**Why Min–Max:** transparent, standard weighted-scoring practice, produces an intuitive 0–100 spread where the best alternative on each criterion gets 100 and the worst gets 0, and matches the 0–100 scoring scale implied by the brief’s illustrative scores. **Known limitation:** Min–Max amplifies small raw differences when the range is small (notably cost per passenger ranges only RM0.4375–RM0.4464), so a Ratio-to-Best check is included on the `Method_Check` sheet and discussed in Section 5.6.

**Worked examples:** Route C Resource Efficiency = (0.06528 − 0.06094) ÷ (0.06528 − 0.06094) × 100 = 100; Route A Resource Efficiency = (0.06528 − 0.06429) ÷ (0.06528 − 0.06094) × 100 = 22.86; Route B Operating Cost = (0.44643 − 0.44444) ÷ (0.44643 − 0.43750) × 100 = 22.22; Route B Demand = (3,600 − 2,800) ÷ (3,600 − 2,800) × 100 = 100.

## 5. Model Calculations and Results

### 5.1 Raw measures and normalisation ranges

**Table 5.1 — Raw measures by route with Min / Max / Range**

| Criterion | Unit | Route A | Route B | Route C | Min | Max | Range |
|---|---|---|---|---|---|---|---|
| Resource Efficiency | L/pax | 0.06429 | 0.06528 | 0.06094 | 0.06094 | 0.06528 | 0.00434 |
| Passenger Demand | pax/day | 2,800 | 3,600 | 3,200 | 2,800 | 3,600 | 800 |
| Accessibility | people | 62,000 | 78,000 | 70,000 | 62,000 | 78,000 | 16,000 |
| Operating Cost | RM/pax | 0.44643 | 0.44444 | 0.43750 | 0.43750 | 0.44643 | 0.00893 |

### 5.2 Normalised scores (Min–Max, 0–100; 100 = best)

**Table 5.2 — Normalised criterion scores**

| Criterion | Direction | Weight | Route A | Route B | Route C | Best |
|---|---|---|---|---|---|---|
| Resource Efficiency | Lower better | 30% | 22.86 | 0.00 | 100.00 | Route C |
| Passenger Demand | Higher better | 25% | 0.00 | 100.00 | 50.00 | Route B |
| Accessibility | Higher better | 25% | 0.00 | 100.00 | 50.00 | Route B |
| Operating Cost | Lower better | 20% | 0.00 | 22.22 | 100.00 | Route C |

### 5.3 Weighted contributions, total score and ranking

**Table 5.3 — Weighted scoring calculations (score × weight)**

| Criterion | Weight | A Score | A Weighted | B Score | B Weighted | C Score | C Weighted |
|---|---|---|---|---|---|---|---|
| Resource Efficiency | 30% | 22.86 | 6.86 | 0.00 | 0.00 | 100.00 | 30.00 |
| Passenger Demand | 25% | 0.00 | 0.00 | 100.00 | 25.00 | 50.00 | 12.50 |
| Accessibility | 25% | 0.00 | 0.00 | 100.00 | 25.00 | 50.00 | 12.50 |
| Operating Cost | 20% | 0.00 | 0.00 | 22.22 | 4.44 | 100.00 | 20.00 |
| TOTAL | 100% | — | 6.86 | — | 54.44 | — | 75.00 |
| RANK | — | — | 3 | — | 2 | — | 1 |

**Table 5.4 — Ranked result and gaps**

| Rank | Route | Weighted Score (0–100) | Gap from Best | Interpretation |
|---|---|---|---|---|
| 1 | Route C | 75.00 | 0.00 | Recommended: strongest efficiency and cost, balanced coverage. |
| 2 | Route B | 54.44 | −20.56 | Strongest demand and accessibility; penalised by worst fuel/pax and higher cost/pax. |
| 3 | Route A | 6.86 | −68.14 | Lowest demand, accessibility and cost score; second-worst fuel/pax; only advantage is absolute totals. |

### 5.4 Interpretation (ready to adapt for report Section 5)

Route C achieves the highest weighted score (**75.00 out of 100**), 20.56 points ahead of Route B (54.44) and 68.14 points ahead of Route A (6.86). Its leading position is driven by scoring best on the two resource/financial criteria: Resource Efficiency (100, weight 30%) and Operating Cost (100, weight 20%). It also receives moderate scores for Passenger Demand (50) and Accessibility (50), because Route B serves more passengers (3,600 vs 3,200) and more population (78,000 vs 70,000). Route B ranks second: it scores 100 on both demand and accessibility, but 0 on resource efficiency and 22.22 on operating cost, so its weighted total is 54.44. Route A ranks last: it scores 0 on demand, accessibility and operating cost, and 22.86 on resource efficiency; the Min–Max method assigns 0 to the worst alternative on each criterion, which explains its low total (6.86) relative to its raw performance.

The zero scores are a property of Min–Max normalisation, not a claim that Route A has no value: Route A has the lowest absolute daily fuel (180 L) and lowest operating cost (RM1,250) and the shortest route (18 km). The model penalises it because, per passenger, it is the most expensive to operate, serves the fewest passengers and residents, and its fuel per passenger is 5.2% worse than Route C.

### 5.5 SDG 12.2 resource-efficiency highlight

On the primary resource-efficiency indicator, **fuel per passenger**, Route C uses **0.06094 L/pax**, compared with Route A 0.06429 L/pax and Route B 0.06528 L/pax. This is a **5.2% reduction relative to baseline Route A** and a **6.6% reduction relative to Route B**, while serving more passengers than Route A (3,200 vs 2,800). Full SDG evaluation, baseline comparisons, trade-offs and limitations are in Section 6.

### 5.6 Robustness check: Ratio-to-Best scoring (sensitivity to normalisation method)

To test whether the recommendation depends on the Min–Max method, the same raw data, criteria and weights were scored using **Ratio-to-Best**: for benefit criteria, Score = Value ÷ Max × 100; for cost criteria, Score = Min ÷ Value × 100. This preserves proportional differences and avoids zero scores.

**Table 5.5 — Ratio-to-Best scores and weighted totals (same weights 30/25/25/20)**

| Criterion | Weight | A Score | B Score | C Score | A Weighted | B Weighted | C Weighted |
|---|---|---|---|---|---|---|---|
| Resource Efficiency | 30% | 94.79 | 93.35 | 100.00 | 28.44 | 28.01 | 30.00 |
| Passenger Demand | 25% | 77.78 | 100.00 | 88.89 | 19.44 | 25.00 | 22.22 |
| Accessibility | 25% | 79.49 | 100.00 | 89.74 | 19.87 | 25.00 | 22.44 |
| Operating Cost | 20% | 98.00 | 98.44 | 100.00 | 19.60 | 19.69 | 20.00 |
| TOTAL | 100% | — | — | — | 87.35 | 97.69 | 94.66 |
| RANK | — | — | — | — | 3 | 1 | 2 |

- **Under Ratio-to-Best, Route B ranks first (97.69), Route C second (94.66), Route A third (87.35).** The B–C gap is narrow: 3.03 points (3.1%).
- **Why the ranking flips:** Min–Max sets the worst alternative to 0 and best to 100 on each criterion, which makes Route B’s zero on Resource Efficiency and Route C’s 50s on Demand/Accessibility expensive in relative terms; Ratio-to-Best compresses all scores into a high band, so B’s coverage advantage outweighs C’s efficiency edge under the same 30/25/25/20 weights.
- **How to present it (required for balanced marks):** justify Min–Max as the primary method (standard, transparent 0–100 scaling aligned with the brief’s illustrative score format, and consistent with treating criteria as satisficing/relative performance). Report Route C as the primary recommendation because it leads under the stated primary method and is the clear SDG 12.2 efficiency choice. Explicitly state the Ratio-to-Best result as a limitation/sensitivity finding and describe Route B as a close alternative — especially if stakeholders prioritise accessibility and demand.
- Do not hide the method dependence. Rubric marks reward comparison, interpretation, scenario analysis and critical evaluation of limitations.

## 6. SDG 12.2 Evaluation and Evidence

### 6.1 SDG target and how this project connects to it

> SDG 12 — Responsible Consumption and Production. Target 12.2: “By 2030, achieve the sustainable management and efficient use of natural resources.”

The project does not claim to achieve SDG 12.2 in the real world. It evaluates how route selection may contribute to more efficient use of transport resources by comparing estimated fuel, cost and service coverage across route alternatives. The primary indicator is **fuel per passenger (L/pax)**; supporting indicators are total daily fuel, passengers per litre, cost per passenger, daily passengers, population served, bus stops and route distance.

### 6.2 Indicator values by route

**Table 6.1 — SDG 12.2 and service indicators by route (live values from workbook)**

| Indicator | Route A | Route B | Route C | Direction |
|---|---|---|---|---|
| Daily fuel use (L/day) | 180 | 235 | 195 | Lower is better |
| Daily passengers (pax/day) | 2,800 | 3,600 | 3,200 | Higher is better |
| Fuel per passenger (L/pax) — PRIMARY | 0.06429 | 0.06528 | 0.06094 | Lower is better |
| Fuel per 1,000 passengers (L) | 64.286 | 65.278 | 60.938 | Lower is better |
| Passengers per litre (pax/L) | 15.556 | 15.319 | 16.410 | Higher is better |
| Operating cost (RM/day) | 1,250 | 1,600 | 1,400 | Lower is better |
| Cost per passenger (RM/pax) | 0.44643 | 0.44444 | 0.43750 | Lower is better |
| Population served (people) | 62,000 | 78,000 | 70,000 | Higher is better |
| Bus stops (count) | 12 | 16 | 14 | Higher is better |
| Route distance (km) | 18 | 22 | 20 | Contextual |

### 6.3 Recommended Route C vs baseline Route A (default baseline)

**Table 6.2 — Route C compared with baseline Route A**

| Indicator | Baseline A | Recommended C | Change | % Change | Direction | Assessment |
|---|---|---|---|---|---|---|
| Daily fuel (L/day) | 180 | 195 | +15 | +8.3% | Lower better | Worsens (trade-off) |
| Daily passengers (pax/day) | 2,800 | 3,200 | +400 | +14.3% | Higher better | Improves |
| Fuel per passenger (L/pax) | 0.06429 | 0.06094 | −0.00335 | −5.2% | Lower better | Improves (primary) |
| Fuel per 1,000 pax (L) | 64.286 | 60.938 | −3.348 | −5.2% | Lower better | Improves |
| Passengers per litre (pax/L) | 15.556 | 16.410 | +0.855 | +5.5% | Higher better | Improves |
| Operating cost (RM/day) | 1,250 | 1,400 | +150 | +12.0% | Lower better | Worsens (trade-off) |
| Cost per passenger (RM/pax) | 0.44643 | 0.43750 | −0.00893 | −2.0% | Lower better | Improves |
| Population served (people) | 62,000 | 70,000 | +8,000 | +12.9% | Higher better | Improves |
| Bus stops (count) | 12 | 14 | +2 | +16.7% | Higher better | Improves |
| Route distance (km) | 18 | 20 | +2 | +11.1% | Contextual | Longer route; carries more passengers |

### 6.4 Recommended Route C vs Route B (runner-up comparison)

**Table 6.3 — Route C compared with Route B**

| Indicator | Route B | Route C | Change | % Change | Assessment |
|---|---|---|---|---|---|
| Daily fuel (L/day) | 235 | 195 | −40 | −17.0% | Improves |
| Daily passengers (pax/day) | 3,600 | 3,200 | −400 | −11.1% | Trade-off (fewer passengers) |
| Fuel per passenger (L/pax) | 0.06528 | 0.06094 | −0.00434 | −6.6% | Improves |
| Fuel per 1,000 pax (L) | 65.278 | 60.938 | −4.340 | −6.6% | Improves |
| Passengers per litre (pax/L) | 15.319 | 16.410 | +1.091 | +7.1% | Improves |
| Operating cost (RM/day) | 1,600 | 1,400 | −200 | −12.5% | Improves |
| Cost per passenger (RM/pax) | 0.44444 | 0.43750 | −0.00694 | −1.6% | Improves |
| Population served (people) | 78,000 | 70,000 | −8,000 | −10.3% | Trade-off (less coverage) |
| Bus stops (count) | 16 | 14 | −2 | −12.5% | Trade-off |
| Route distance (km) | 22 | 20 | −2 | −9.1% | Shorter distance |

### 6.5 Ready-to-use evidence statement for report

> Relative to baseline Route A, Route C is estimated to reduce fuel use per passenger from 0.0643 L to 0.0609 L (−5.2%) and operating cost per passenger from RM0.4464 to RM0.4375 (−2.0%), while serving 14.3% more daily passengers and 12.9% more population. In absolute terms, daily fuel use rises 8.3% (180 to 195 L) and operating cost rises 12.0% (RM1,250 to RM1,400). Therefore, the SDG 12.2 contribution is improved resource efficiency per passenger, not an absolute reduction in total fuel. Compared with Route B, Route C uses 17.0% less total daily fuel and 6.6% less fuel per passenger, but serves 11.1% fewer daily passengers and 10.3% less population. These are modelled estimates from the illustrative dataset provided in the course template, not verified real-world impact.

### 6.6 Trade-offs, limitations and further evidence needed

**Table 6.4 — SDG 12.2 limitations and how to address them in the report**

| Limitation / trade-off | Why it matters | What to state / what further evidence is needed |
|---|---|---|
| Efficiency gain vs absolute fuel increase | Route C reduces fuel per passenger but increases total daily fuel (+8.3%) and cost (+12.0%) vs Route A because it does more service. | State both; explain SDG 12.2 resource efficiency is measured per passenger here; future work could examine total fuel caps/vehicle scheduling. |
| Coverage trade-off vs Route B | Route B serves 12.5% more passengers (400) and 11.4% more population (8,000) than C, but is 6.6% less fuel-efficient per passenger. | Present as stakeholder trade-off; Route B is preferable if accessibility/demand priority dominates weights (see scenarios). |
| Synthetic/illustrative data | Numbers are not real observations; cannot claim real-world SDG impact. | Label dataset as illustrative/synthetic; cite the course template; avoid real-world claims; suggest field data validation. |
| No capacity/occupancy data | High demand may mean overcrowding; brief warns both very low and very high occupancy can be problematic. | State assumption that demand is within capacity; collect APC passenger counts, load factors, vehicle capacity, headway. |
| Fuel only, no electricity/emissions | Resource use in a real fleet may include electricity, life-cycle emissions, vehicle type. | State scope (fuel proxy); future work: kWh/km, fuel or energy telemetry, emissions factors, life-cycle analysis. |
| Cost per passenger narrow range | Cost/pax values differ only RM0.4375–RM0.4464; Min–Max amplifies this small spread. | Acknowledge normalisation sensitivity (Ratio-to-Best check flips winner to B narrowly); justify Min–Max as primary and interpret with caution. |
| Static timescale / no timetable | Daily estimates ignore peak/off-peak variation, trips/day and route frequency. | State need for timetable, vehicle-km, peak load data; model could be extended to peak/off-peak scenarios. |

- **Evidence needed for real deployment:** automatic passenger counts (APC), occupancy/load factor and vehicle capacity, fuel or kWh telemetry, operating-cost breakdown, timetable/vehicle-km, zone-to-route catchment mapping, and equity/accessibility checks (age, income, access to schools and health facilities).
- **Do not overclaim:** write “indicates”, “modelled estimate”, “under the stated assumptions” — not “proves”, “achieves SDG 12.2”, or “reduces emissions by …”.

## 7. Scenario, Sensitivity and Robustness Analysis

### 7.1 Alternative weight scenarios

**Table 7.1 — Six weight scenarios (Min–Max scores carried from Model)**

| Scenario | Weights R / D / A / C | Route A | Route B | Route C | Winner | Margin top−2nd |
|---|---|---|---|---|---|---|
| Base case (brief default) | 30 / 25 / 25 / 20 | 6.86 | 54.44 | 75.00 | Route C | 20.56 |
| Equal weights | 25 / 25 / 25 / 25 | 5.71 | 55.56 | 75.00 | Route C | 19.44 |
| SDG / resource-efficiency priority | 45 / 15 / 20 / 20 | 10.29 | 39.44 | 82.50 | Route C | 43.06 |
| Operating-cost priority | 20 / 20 / 20 / 40 | 4.57 | 48.89 | 80.00 | Route C | 31.11 |
| Accessibility & demand priority | 15 / 30 / 35 / 20 | 3.43 | 69.44 | 67.50 | Route B | 1.94 |
| Demand-led priority | 10 / 50 / 20 / 20 | 2.29 | 74.44 | 65.00 | Route B | 9.44 |

R = Resource Efficiency; D = Passenger Demand; A = Accessibility; C = Operating Cost. All rows sum to 100%. In the workbook, edit weights in `Scenarios!C5:F10`; the winner column and margin update automatically.

### 7.2 One-way sensitivity: varying Resource Efficiency weight

The other three weights retain their base-case proportions (Demand : Accessibility : Cost = 25 : 25 : 20). Full table (0%–60% in 5% steps) is on the `Sensitivity` sheet. Selected rows:

**Table 7.2 — Sensitivity to Resource Efficiency weight (base-proportional allocation of remaining weights)**

| Resource Weight | Demand Weight | Access Weight | Cost Weight | Route A | Route B | Route C | Winner | C − B gap |
|---|---|---|---|---|---|---|---|---|
| 0% | 35.7% | 35.7% | 28.6% | 0.00 | 77.78 | 64.29 | Route B | −13.49 |
| 5% | 33.9% | 33.9% | 27.1% | 1.14 | 73.89 | 66.07 | Route B | −7.82 |
| 10% | 32.1% | 32.1% | 25.7% | 2.29 | 70.00 | 67.86 | Route B | −2.14 |
| 15% | 30.4% | 30.4% | 24.3% | 3.43 | 66.11 | 69.64 | Route C | +3.53 |
| 20% | 28.6% | 28.6% | 22.9% | 4.57 | 62.22 | 71.43 | Route C | +9.21 |
| 30% (base) | 25.0% | 25.0% | 20.0% | 6.86 | 54.44 | 75.00 | Route C | +20.56 |
| 45% | 19.6% | 19.6% | 15.7% | 10.29 | 42.78 | 80.36 | Route C | +37.58 |
| 60% | 14.3% | 14.3% | 11.4% | 13.71 | 31.11 | 85.71 | Route C | +54.60 |

- **Break-even point:** under base-proportional allocation, Route C overtakes Route B when the Resource Efficiency weight exceeds **≈11.9%**. Algebraically, C − B = 113.49r − 13.49 percentage points (r as a decimal share), zero at r = 0.1189.
- At 10% Resource Efficiency, Route B leads 70.00 vs 67.86; at 15%, Route C leads 69.64 vs 66.11. From 15% to 60%, Route C leads every tested row (margin grows +3.53 to +54.60 points). Route A never ranks first in the tested range.
- **Combined robustness story:** Route C is robust across 4/6 scenarios and across resource weights ≥15% in the base-proportional sensitivity, but Route B becomes preferable when accessibility and demand together receive 65% weight or demand receives 50% weight. Ratio-to-Best scoring also puts B narrowly first (97.69 vs 94.66).
- **Recommended report framing:** present Route C as the primary recommendation under the stated base weights and Min–Max method because it best serves SDG 12.2 efficiency and unit cost; present Route B as the runner-up/coverage alternative and state the conditions under which it would win.

## 8. Excel Workbook Guide (Technical Handover)

### 8.1 Sheet map

**Table 8.1 — Workbook sheets and what to reference**

| Sheet | Purpose / key content | Important cells |
|---|---|---|
| README | Guide, colour legend, editing rules, live headline results, assumptions/caveats. | B36:B39 headline results |
| Demographic_Data | 12 zones, raw demographic data, demand index formula check, summary statistics. | A5:H17 data; A20:D29 stats |
| Route_Alternatives | Route raw data A–G; live derived metrics H–K (fuel/pax, cost/pax, pax/L, fuel per 1,000). | A4:K7; derived H6:K8 |
| Model | Criteria/weights (yellow E6:E9), raw measures, Min–Max scores, weighted contributions, ranking & recommendation. | E6:E9 weights; C24:E27 scores; D35/F35/H35 totals; B43 recommended route; D43 top score |
| SDG_Indicators | Indicators by route; baseline-vs-recommended live comparison; SDG notes & limitations. | B4 baseline dropdown (Route A default); B5 recommended route; B16:G25 comparison; B9:K11 indicators |
| Scenarios | Six weight profiles with live scores, winner and margin; scenario chart. | C5:F10 editable weights; H5:J10 scores; L5:L10 winner; K/M score/margin |
| Sensitivity | Resource-Efficiency weight varied 0%–60% (5% steps), other weights derived in 25:25:20 ratio; sensitivity chart. | A5:A17 editable weights; F5:H17 scores; I5:I17 winner; L5:L17 C−B gap |
| Method_Check | Ratio-to-Best alternative scoring and method comparison summary. | B5:H8 ratio scores/weighted; F9:H9 totals; B14:H16 method summary |
| Results_Summary | Live snapshot for report/mock-ups: headline, ranking table, SDG snapshot, scenario winners, key message. | C5:C8 headline; A12:H14 ranking; A18:E23 SDG; A27:D32 scenarios |

### 8.2 Editable inputs and integrity checks

**Table 8.2 — Where to edit and what to check**

| Editable location (yellow) | What it controls | Check |
|---|---|---|
| Model!E6:E9 | Four criteria weights (must sum to 100%). | Model!E10 = 100%; Model!F10 says OK — weights sum to 100%. |
| Scenarios!C5:F10 | Six scenario weight profiles (each row must sum to 100%). | Scenarios!G5:G10 says OK. |
| Sensitivity!A5:A17 | Resource Efficiency weight steps 0%–60%; other three derived automatically. | Sensitivity!E5:E17 says OK. |
| SDG_Indicators!B4 | Baseline route dropdown: Route A / Route B / Route C (default Route A). | Baseline and % change recalc; Results_Summary SDG snapshot updates. |

**Colour legend:** yellow fill = editable input; white = live formula; light blue = total/summary row; green = recommended/winning outcome (conditional formatting). Do not overwrite formula cells; if inserting/deleting rows or columns, update dependent formulas and re-check all sheets.

**Full recalculation:** the workbook is set to recalculate on load. If opening in a viewer that shows 0 or blank formula results, open in Microsoft Excel, LibreOffice Calc or Google Sheets, enable editing/calculation or press F9. Formula results were independently recalculated and verified: Model recommended route = Route C; totals C 75.00, B 54.44, A 6.86; SDG C vs A fuel/pax −5.2%; Scenarios Route B wins rows 9–10; Sensitivity Route B wins 0–10% and Route C from 15%; Method_Check Route B first at 97.69; no formula errors.

### 8.3 Key formula reference

**Table 8.3 — Key working formulas in the workbook**

| Sheet / cell | Formula (example) | What it does |
|---|---|---|
| Route_Alternatives!H6 | =IF(E6=0,"",F6/E6) | Fuel per passenger = daily fuel ÷ daily passengers (cost/pax similar in I6; pax/L in J6). |
| Model!C24 | =IF($H$15=0,100,($G$15-C15)/$H$15*100) | Min–Max score for a lower-is-better criterion (Resource Efficiency, Route A). |
| Model!C25 | =IF($H$16=0,100,(C16-$F$16)/$H$16*100) | Min–Max score for a higher-is-better criterion (Passenger Demand, Route A). |
| Model!D31 | =C31*$B31 | Weighted contribution = score × weight. |
| Model!D35 | =SUM(D31:D34) | Total weighted score (Route A; F35 for B, H35 for C). |
| Model!C39 | =RANK(B39,$B$39:$B$41,0) | Rank 1 = highest weighted score. |
| Model!B43 | =INDEX($A$39:$A$41,MATCH(MAX($B$39:$B$41),$B$39:$B$41,0)) | Recommended route name (Route C under default weights). |
| SDG_Indicators!B16 | =INDEX($B$9:$B$11,MATCH($B$4,$A$9:$A$11,0)) | Baseline value for daily fuel, selected via B4 dropdown. |
| SDG_Indicators!E18 | =IF(B18=0,"",D18/B18) | Percentage change from baseline to recommended route (fuel per passenger row). |
| Scenarios!H5 | =$C5*Model!$C$24+$D5*Model!$C$25+$E5*Model!$C$26+$F5*Model!$C$27 | Scenario Route A weighted score using Model normalised scores. |
| Scenarios!L5 | =IF(K5=H5,"Route A",IF(K5=I5,"Route B","Route C")) | Scenario winning route. |
| Sensitivity!B5 | =(1-$A5)*25/70 | Demand weight derived from remaining weight in base ratio (25/70); C and D use the same pattern. |
| Method_Check!C5 | =MIN(Model!$C$15:$E$15)/Model!C15*100 | Ratio-to-Best score for lower-is-better criterion; higher-is-better uses value ÷ MAX × 100. |
| Results_Summary!C7 | =INDEX(Model!A39:A41,MATCH(LARGE(Model!B39:B41,2),Model!B39:B41,0)) | Runner-up route name. |

## 9. Report Team Handover

### 9.1 Rubric-to-section mapping and where to find content

**Table 9.1 — Report rubric mapping (40 marks)**

| Report item | Marks | Where to get content | Must include |
|---|---|---|---|
| 1. AITCS paper format | 2 | Template file 1bit30303articletemplateaitcs.docx | A4, 1-inch margins, Times New Roman 11, numbered headings, justified text, table/figure caption style, reference style, author/affiliation block. |
| 2. Abstract | 3 | Sample in Section 9.2 below (146 words) | One paragraph, 70–150 words, five-sentence structure: background/problem → objective/scope → methods/data → key findings → discussion/future work. No citations or undefined abbreviations. |
| 3. Keywords | 1 | Section 9.2 | 4–6 keywords covering DSS, public transit, SDG 12.2, weighted scoring, scenario/sensitivity. |
| 4. Introduction | 2 | Sections 2, 4.1–4.3 | Context (public transit + SDG 12.2), problem statement, objectives, scope, intended users, report organisation paragraph. |
| 5. Related Work / Literature Review | 4 | Section 9.5 reference plan | 2020–2025 credible academic sources; max 3 sub-topics; DSS in transport decisions, MCDM/weighted scoring/AHP/TOPSIS for route planning, sustainable transit/SDG 12 resource efficiency, data preparation/indicators. |
| 6. Methodology (Simon Model) | 4 | Section 9.4 Simon mapping | Explicit Simon phases: Intelligence → Design → Choice → Implementation, mapped to what the group actually did; data, criteria, weights, model formula, tools. |
| 7. Analysis and Design | 8 | Sections 4.4–4.5, 8, 10 | DSS flow/architecture, decision model design, flowchart/decision tree/influence diagram/production rules, criteria/weights/calculation logic, 6 interface mock-up walkthrough, how users interact, usability rationale. |
| 8. Results, comparison and recommendation | 10 | Sections 5, 6, 7; workbook Results_Summary | Scores/ranking tables, alternative comparison, interpretation of why C wins, scenario & sensitivity analysis, ratio-method robustness, recommendation with evidence and trade-offs. Include figures/charts. |
| 9. SDG 12.2 evaluation and evidence | 2 | Section 6 | Target 12.2 link, specific indicators, baseline/comparison point, direction of improvement, evidence numbers, trade-offs, data limitations, further evidence required. No unsupported claims. |
| 10. Conclusion | 2 | Sections 1, 6.6, 7.3 | Summarise findings relative to objectives, restate recommendation and SDG contribution, limitations, future work (field data, more routes/criteria, dynamic monitoring). |
| 11. References | 2 | Section 9.5 | Minimum 7 in-text citations, published 2021–2026, IEEE `[1]` style, no blogs/YouTube/Wikipedia/Facebook/Twitter/forums; every in-text citation listed and vice versa. |

**Table 9.2 — Prototype rubric mapping (40 marks) — where the evidence lives**

| Prototype rubric item | Marks | Evidence in this pack / workbook |
|---|---|---|
| Interface mock-ups and usability | 8 | Section 10: six labelled screen specs, global layout, screen flow, usability checklist; mock-up team produces images. |
| Decision model (spreadsheet formulas work) | 6 | Workbook Model, SDG_Indicators, Scenarios, Sensitivity, Method_Check — live formulas; Section 8.3 formula reference. |
| Weights, scoring | 6 | Section 4.4–4.5, 5.2–5.3; workbook Model!E6:E9, C24:E27; justification text. |
| Comparison and interpretation of alternatives | 10 | Section 5.4–5.5, 6.2–6.5; Tables 5.3–5.5, 6.1–6.3; ranked result and trade-offs. |
| SDG 12.2 evaluation and resource-efficiency indicators | 6 | Section 6; workbook SDG_Indicators; primary fuel/pax indicator, baseline, % change, limitations. |
| Scenario / what-if analysis and recommendation | 4 | Section 7; workbook Scenarios, Sensitivity, Results_Summary keys; Route C recommendation with robustness conditions. |

### 9.2 Sample abstract and keywords

Sample abstract (**146 words**, within the 70–150 word requirement; adapt wording but keep facts consistent):

> Public transit planning requires balancing passenger demand, accessibility, operating cost, and resource use. City planners need a transparent way to compare route alternatives before committing limited resources. This study designs a decision support system (DSS) concept and spreadsheet decision model to evaluate three bus routes (A, B, C) for SDG 12.2. Using illustrative demographic and route data, a Weighted Scoring Model with min–max normalisation and weights of 30%, 25%, 25%, and 20% was applied, supported by six static interface mock-ups. Route C ranked first with 75.0/100, ahead of Route B (54.4) and Route A (6.9), reducing fuel use and operating cost per passenger by 5.2% and 2.0% against Route A while serving 14.3% more passengers. Scenario and sensitivity analyses show Route B overtakes Route C when accessibility and demand are prioritised. The results support Route C as the primary recommendation while highlighting trade-offs and data limitations.

**Keywords (6):** Decision Support System; Public Transit; Sustainable Development Goal 12.2; Weighted Scoring Model; Route Planning; Sensitivity Analysis.

Check the final abstract word count with your word processor (target 70–150 words) and ensure it contains no citations or undefined abbreviations if the template/lecturer requires that.

### 9.3 Suggested report structure and page budget (10–15 pages)

**Table 9.3 — Suggested structure aligned to rubric and AITCS template**

| Section | Suggested pages | Core content to write |
|---|---|---|
| Title, abstract, keywords | 0.75 | From Section 9.2; title e.g. “A Decision Support System for Sustainable Public Transit Route Selection under SDG 12.2”. |
| 1. Introduction | 1.25 | Background (urban transit, resource use), problem statement, objectives, scope, intended users, report organisation. |
| 2. Related Work | 1.5–2 | Three sub-topics: DSS in transport; MCDM/weighted scoring for route decisions; sustainable transit & SDG 12.2 indicators (2020–2025 sources). |
| 3. Methodology (Simon Model) | 1–1.5 | Simon phases table/figure; dataset source/preparation; criteria/weights; Min–Max weighted scoring; what-if/sensitivity methods. |
| 4. Analysis and Design | 2–2.5 | DSS requirements/users, system flow, decision model & formula, decision-tree/flowchart/influence diagram, six interface mock-ups and user interaction explanation. |
| 5. Results, Comparison and Recommendation | 2.5–3 | Tables 5.1–5.5, 6.2–6.3, 7.1–7.2; charts; interpretation; comparison with B/A; ratio check; recommendation C. |
| 6. SDG 12.2 Evaluation and Evidence | 1–1.5 | Target 12.2, primary/supporting indicators, baseline, direction, exact evidence statement, trade-offs, limitations, further evidence. |
| 7. Conclusion | 0.75 | Answer objectives, summarise C recommendation and caveats, future work. |
| References | 1 | 7+ IEEE-style references, 2021–2026. |
| Total | ≈12–14 | Stay within 10–15 pages including references; check final page count. |

### 9.4 Methodology — Simon Model mapping

**Table 9.4 — Simon Model phases mapped to this project**

| Simon phase | What the group did / should describe | Evidence / artefact |
|---|---|---|
| Intelligence (problem finding) | Identified the city-planning problem: choosing a route that balances demand, accessibility, operating cost and fuel efficiency; analysed 12-zone demographic data and 3 route alternatives; identified data gaps (capacity, emissions, timetable). | Sections 3, 4.1; workbook Demographic_Data, Route_Alternatives. |
| Design (options & model) | Defined criteria and justified weights; selected Min–Max normalisation and weighted scoring; built spreadsheet model; designed scenarios, sensitivity and six DSS screens; planned what-if analysis. | Sections 4.4–4.5, 7, 10; workbook Model, Scenarios, Sensitivity, mock-up specs. |
| Choice (select alternative) | Calculated normalised scores, weighted totals and ranking; compared alternatives; ran scenario/sensitivity and Ratio-to-Best robustness check; selected Route C with Route B as runner-up and conditions. | Sections 5, 6, 7; workbook Model, Results_Summary, Method_Check. |
| Implementation (use/monitor) | Produced static mock-ups showing how planners would interact; defined recommendation, monitoring indicators (fuel/pax, cost/pax, coverage) and further data needed for real deployment (not a programmed prototype). | Sections 6.6, 10; mock-up images; proposed monitoring indicators. |

In the report, state explicitly: “The methodology follows Simon’s decision-making model (Intelligence, Design, Choice and Implementation) adapted to a decision-support design task without programming.” Include a simple four-box flow figure if useful.

### 9.5 Analysis & Design content (8 marks) — what to draw and explain

- **DSS system flow (Figure suggestion):** Data input (Demographic_Data + Route_Alternatives) → Data preparation/derivation (fuel/pax, cost/pax) → Criteria & weights → Min–Max scoring → Weighted ranking → SDG evaluation & baseline comparison → Scenario/sensitivity what-if → Recommendation & report export. Add arrows showing user interaction across Screens 1–6.
- **Decision model logic:** include formulas (Equations 1–3: Min–Max cost/benefit, weighted total) as numbered equations per template; show a worked calculation for Route C or B; include criteria/weights table.
- **Decision tree / production rules suggestion:** start with “Is Resource Efficiency weight ≥ ~11.9%?” → if yes consider Route C vs B on demand/accessibility priority; examples: IF accessibility+demand combined weight ≥65% THEN Route B leads; IF resource efficiency weight ≥15% under base proportional allocation THEN Route C ranks first; IF baseline = Route A and recommended = Route C THEN fuel/pax −5.2% and cost/pax −2.0%; ELSE recompute comparison. Include these as illustrative rules in a box/table.
- **User interaction walkthrough:** Screen 1 → 2 → 3 → 4 → 5 → 6, what user selects/reads on each screen, weight sliders/feedback, disclaimer and audit trail; reference mock-up figure labels/callouts.
- **Usability rationale:** consistent layout, numbered labels, units/directions shown, plain-language explanations, colour+text (not colour only), weight-sum validation, clear recommendation/trade-off messages, visible data disclaimer.

### 9.6 Related Work and References plan

You must write the literature review in your own words and cite **7 or more** credible sources. The rubric expects Related Work sources from **2020–2025** and References dated **2021–2026**. Use academic databases (Google Scholar, IEEE Xplore, ScienceDirect, Scopus, UTHM library) and official institutional reports; do not use blogs, YouTube, Wikipedia, Facebook, Twitter or forums. Every citation must be real and verified by you — do not fabricate citation details. Use IEEE style `[1]` in text and a numbered reference list at the end, following the AITCS template format.

**Table 9.5 — Reference slots to fill (verify author, year, title, venue, DOI/URL yourself)**

| Slot | Topic / role in report | Suggested search keywords | Source type |
|---|---|---|---|
| [1] | SDG 12 / Target 12.2 definition and sustainable consumption & production context | SDG 12.2 sustainable management efficient use natural resources | United Nations official SDG page (sdgs.un.org/goals/goal12) — verify date; may need recent academic source too |
| [2] | DSS concepts and role in decision-making / Simon model context | decision support systems review decision making 2021 2022 2023 | Recent journal review / classic Simon book (if allowed, but ensure 7 refs meet 2021–2026) |
| [3] | Public transit route planning and evaluation criteria | public transit route planning evaluation criteria accessibility demand cost | Transportation / urban planning journal 2020–2025 |
| [4] | Multi-criteria decision methods (weighted scoring / AHP / TOPSIS) in transport | weighted scoring AHP TOPSIS public transport route selection | Journal article 2020–2025 |
| [5] | Sustainable urban transport and resource/energy efficiency indicators | sustainable public transport energy efficiency fuel per passenger indicators | Journal/review 2020–2025 or IEA/UITP report |
| [6] | Accessibility, service coverage and equity in transit planning | transit accessibility equity population served service coverage | Journal article 2020–2025 |
| [7] | Sensitivity analysis / robustness / scenario analysis in MCDM | MCDM sensitivity analysis weight changes robustness | Journal article 2020–2025 |
| Optional [8–10] | Spreadsheet decision support/transparency, Malaysian/ Johor transit context (if verifiable), SDG indicator frameworks | spreadsheet decision support transparency; Johor public transport; SDG 12.2 indicators | Recent journal articles / official reports |

**Citation checklist:** ≥7 in-text citations; all references from 2021–2026 (except a classic method book if your lecturer permits, but keep enough recent references); no prohibited web sources; consistent IEEE format; every reference cited in the report text; every in-text citation appears in References.

### 9.7 Report wording: use and avoid

- **Use:** “illustrative/synthetic dataset provided in the course template”; “modelled estimate”; “under the base weights of 30/25/25/20 and Min–Max normalisation”; “Route C is the primary recommendation, with Route B as runner-up when accessibility/demand are prioritised”; “the estimated contribution to SDG 12.2 is improved fuel efficiency per passenger relative to baseline Route A”; “a Ratio-to-Best check places Route B narrowly first, showing sensitivity to normalisation”.
- **Avoid:** claiming the data are official Johor statistics; claiming the project “achieves SDG 12.2” or “reduces emissions”; hiding the total-fuel/total-cost increase vs Route A; hiding the Ratio-to-Best result or Route B scenario wins; copying the template’s Illustrative_Scores.
- **Consistency:** every number in the report must match `Results_Summary` and the mock-ups. If any group member changes weights in the workbook, re-export all numbers and update every deliverable together.

### 9.8 Suggested tables and figures for the report

**Table 9.6 — Suggested report exhibits (use consistent numbering)**

| Exhibit | Content | Source in this pack/workbook |
|---|---|---|
| Table 1 | Demographic dataset summary (12 zones) or summary statistics | Section 3.2 / Demographic_Data |
| Table 2 | Route alternatives raw data and derived metrics | Table 3.2 / Route_Alternatives |
| Table 3 | Criteria, direction, weights and justification | Table 4.3 / Model |
| Table 4 | Normalised scores (Min–Max) | Table 5.2 / Model C24:E27 |
| Table 5 | Weighted score calculation and ranking | Tables 5.3–5.4 / Model |
| Table 6 | SDG 12.2 indicators by route and baseline comparison (A vs C, B vs C) | Tables 6.1–6.3 / SDG_Indicators |
| Table 7 | Scenario what-if results and sensitivity summary | Tables 7.1–7.2 / Scenarios, Sensitivity |
| Table 8 | Ratio-to-Best robustness check | Table 5.5 / Method_Check |
| Figure 1 | Simon Model methodology flow (Intelligence → Design → Choice → Implementation) | Section 9.4 |
| Figure 2 | DSS system flow / decision model architecture | Section 9.5 |
| Figure 3 | Weighted scores by route (bar chart) / sensitivity line chart | Workbook Model and Sensitivity charts; recreate cleanly |
| Figures 4–9 (or composite) | Six labelled interface mock-up screens | Section 10 + mock-up images |
| Figure 10 (optional) | Screen flow diagram across Screens 1–6 | Section 10.4 |

Every table/figure must be referenced in the text and have a caption in AITCS style (e.g., “Table 5: …”, “Figure 4: …”). Include source note: “Source: authors’ calculation based on the BIT30303 SDG 12 dataset template (illustrative data).”

## 10. Mock-up Team Handover — Screen Specifications

### 10.1 Deliverable and design approach

Create **six labelled static interface screens** (Figma, Canva, PowerPoint, draw.io or similar) showing how a city planner would understand the problem, inspect data, compare alternatives, adjust weights, view the SDG 12.2 evaluation, and understand the recommendation. Screens are static and do not need to be connected to a database. Add numbered callout labels (1, 2, 3 …) on each screen with a short caption/legend underneath explaining each element — this directly addresses the rubric’s “labelled interface mock-ups” and “usability” marks (8 marks).

- Canvas suggestion: desktop 1440 × 1024 px (or 1366 × 768 px) landscape; use consistent grid, generous white space, sans-serif font (e.g., Inter, Roboto, Arial), body ≥14 px in the design (legible when pasted into report).
- Use the same global frame on every screen: top bar with product name, current user role chip, dataset disclaimer; left sidebar navigation with 6 screens; main content area; footer with data source + “Static mock-up — illustrative data”.

### 10.2 Global layout, labels and colour system

**Table 10.1 — Suggested design tokens**

| Element | Specification |
|---|---|
| Product name / header | “TransitDSS — Johor Public Transit Route Decision Support” \| role chip “City Planner” \| badge “MOCK-UP”. |
| Primary colour | Navy #1F3864 (headers, navigation active state, primary text); accent blue #2F5597. |
| Background / cards | Page #F5F7FB or white; cards white with light border #D9E2F3; section header fill #D9E2F3. |
| Route colours (consistent across screens) | Route A = amber #ED7D31; Route B = blue #4472C4; Route C = green #70AD47. Always pair colour with route name text/label so colour-blind users can read it. |
| Status colours | Recommended/positive = #375623 on #E2EFDA; warning/trade-off = #843C0C on #FCE4D6; neutral text #404040. |
| Typography hierarchy | Screen title 28–32 px bold; section headings 18–20 px bold; body 14–16 px; captions/labels 12–13 px; KPI numbers 28–36 px bold. |
| Data disclaimer (every screen footer) | “Data: illustrative BIT30303 SDG 12 course dataset (not official statistics) \| Results are modelled estimates, not verified real-world SDG impact.” |
| Callout labels | Numbered circles ①–⑧ near elements + legend box below or beside screen: “1. Decision question”, “2. KPI cards”, etc. |
| Navigation & flow | Left sidebar: 1 Overview · 2 Demographics · 3 Alternatives · 4 Criteria & Scoring · 5 SDG 12.2 · 6 Recommendation & What-if. Active item highlighted; breadcrumb/back-next buttons. |

### 10.3 Screen-by-screen specifications (use exact numbers from workbook)

#### Screen 1 — Problem overview and data summary

- **Purpose:** orient the planner; state decision question, scope, data source, headline context and caveats.
- **Header/title:** “Screen 1 — Problem Overview & Data Summary”; subtitle “Compare bus route alternatives for sustainable public transit (SDG 12.2)”.
- **Layout:** (1) Decision question card at top; (2) four KPI cards in a row: “12 zones”, “285,000 population”, “113,000 peak-hour passengers”, “3 route alternatives”; (3) small “Baseline route: Route A (current/standard service)” chip; (4) data source & limitations panel; (5) mini bar chart “Top 5 zones by passenger demand index” [Pasir Gudang 100.0, Tebrau 85.7, Iskandar Puteri 80.0, Johor Jaya 72.9, Skudai 70.0]; (6) primary button “Analyse passenger demand →” and secondary “View assumptions”.
- **Labels/callouts:** ① decision question; ② KPI cards; ③ baseline selector/info; ④ data source & synthetic-data disclaimer; ⑤ top demand zones chart; ⑥ navigation/start button.
- **Interaction notes:** selecting baseline shows a dropdown (mock-up static) with Route A/B/C; hover/help icon on data disclaimer explains synthetic dataset & limitations (no capacity/timetable/emissions).

#### Screen 2 — Demographic and passenger-demand analysis

- **Purpose:** let planner explore the 12 zones, demand concentration and social infrastructure; understand where demand comes from.
- **Layout:** (1) filter/sort controls (mock-up: Zone dropdown, “Sort: Demand index ↓”); (2) summary stat strip: total population 285,000; peak-hour passengers 113,000; schools 161; health facilities 106; average median age 30.3; (3) left: table of 12 zones (Zone, Population, Peak-Hour Passengers, Median Age, Schools, Health Facilities, Demand Index) — display all or top 8 with scroll; right: horizontal bar chart of demand index by zone or scatter population vs peak-hour passengers; (4) insight callout: “Pasir Gudang has the highest demand index (100.0; 14,000 peak-hour passengers). Kempas has the lowest (48.6; 6,800).” (5) secondary insight: “Top three demand zones: Pasir Gudang, Tebrau, Iskandar Puteri.”
- **Exact data:** use Table 3.1 values. Highlight top 3 rows subtly; do not invent additional metrics.
- **Labels/callouts:** ① filters/sort; ② summary stats; ③ zone table with units; ④ demand chart; ⑤ insights panel; ⑥ next button “Compare route alternatives →”.
- **Usability notes:** show units in headers; include search/filter affordance (static); table rows readable, alternate row shading; labels for every icon.

#### Screen 3 — Route alternatives and comparison

- **Purpose:** compare raw performance of Route A, B and C side by side before weighting.
- **Layout:** (1) three route cards across top with route colour, name, key facts: Route A — 18 km, 12 stops, 2,800 pax/day, 62,000 pop, 180 L fuel, RM1,250 cost; Route B — 22 km, 16 stops, 3,600 pax/day, 78,000 pop, 235 L, RM1,600; Route C — 20 km, 14 stops, 3,200 pax/day, 70,000 pop, 195 L, RM1,400; (2) comparison table below with derived metrics: Fuel per passenger 0.06429 / 0.06528 / 0.06094 L/pax (↓ lower better); Cost per passenger RM0.4464 / RM0.4444 / RM0.4375 (↓ lower better); Passengers per litre 15.56 / 15.32 / 16.41 (↑ higher better); (3) four mini bar charts or bar group for key metrics with direction arrows; (4) note “Lower fuel/cost per passenger is better; higher passengers/population served is better”; (5) button “Set criteria & weights →”.
- **Labels/callouts:** ① route cards; ② raw data table; ③ direction indicators/units; ④ mini charts; ⑤ proceed button; ⑥ data disclaimer footer.

#### Screen 4 — Criteria, weights, scores and ranking

- **Purpose:** make the decision model transparent — user adjusts weights and sees normalised scores, weighted contributions and ranking.
- **Layout:** (1) header “Decision criteria & weights”; four weight controls/sliders or number inputs with icons: Resource Efficiency 30% (lower fuel/pax better), Passenger Demand 25% (higher pax/day better), Accessibility 25% (higher population served better), Operating Cost 20% (lower cost/pax better) + green sum indicator “Total = 100% ✓”; (2) table of normalised scores (0–100): criteria rows × Route A/B/C columns: Resource 22.86 / 0 / 100; Demand 0 / 100 / 50; Accessibility 0 / 100 / 50; Cost 0 / 22.22 / 100; (3) weighted contribution stacked/grouped bar or table (A 6.86; B 54.44; C 75.00); (4) ranking cards: #1 Route C 75.00 RECOMMENDED (green badge), #2 Route B 54.44, #3 Route A 6.86; (5) formula tooltip card: “Lower is better: (Max − Value)/(Max − Min)×100; Higher is better: (Value − Min)/(Max − Min)×100; Total = Σ weight × score”; (6) buttons “Run scenario analysis →” / “Reset weights”.
- **Labels/callouts:** ① weight inputs & sum check; ② criteria/direction; ③ score table; ④ weighted totals/ranking; ⑤ formula/explanation; ⑥ scenario/next button.
- **Usability:** if slider moved in real tool weights sum check would prevent error; show exact percentages next to sliders; include accessible text labels not just colour.

#### Screen 5 — Resource-efficiency and SDG 12.2 evaluation

- **Purpose:** evaluate the recommended alternative against a baseline using SDG 12.2 indicators and honest trade-offs.
- **Layout:** (1) header “SDG 12.2 — Responsible Consumption & Production: efficient use of transport resources”; target quote; (2) baseline selector showing “Baseline: Route A” and comparison chip “Recommended: Route C”; (3) KPI change cards: Fuel per passenger 0.0643 → 0.0609 L/pax (−5.2% improvement, green ↓), Cost per passenger RM0.4464 → RM0.4375 (−2.0% improvement), Daily passengers 2,800 → 3,200 (+14.3%), Population served 62,000 → 70,000 (+12.9%), plus a trade-off warning card in amber: Total daily fuel 180 → 195 L (+8.3%) and Operating cost RM1,250 → RM1,400 (+12.0%); (4) bar chart “Fuel per passenger (L/pax) — lower is better” with values 0.06429, 0.06528, 0.06094 and Route C highlighted; (5) “Trade-offs & limitations” expandable panel: vs Route B fuel/pax −6.6% & total fuel −17.0% but passengers −11.1% & population −10.3%; dataset illustrative/synthetic; no capacity/emissions data; (6) disclaimer “Modelled estimate from illustrative data; not verified real-world SDG impact”.
- **Labels/callouts:** ① SDG target/badge; ② baseline selector; ③ KPI comparison cards with direction arrows; ④ fuel/pax chart; ⑤ trade-off/limitation panel; ⑥ evidence/disclaimer.

#### Screen 6 — Recommendation and what-if/scenario comparison

- **Purpose:** present recommendation transparently and allow planner to test how ranking changes with weights.
- **Layout:** (1) recommendation banner: “Recommended: Route C — Weighted Score 75.00 / 100” + three reason bullets: lowest fuel per passenger (0.0609 L/pax; −5.2% vs Route A), lowest cost per passenger (RM0.4375; −2.0% vs A), balanced coverage (3,200 pax/day; 70,000 population served); (2) trade-off box: vs A total fuel +8.3%, total cost +12.0%; vs B serves 11.1% fewer passengers & 10.3% less population; (3) scenario comparison table with all six scenarios and winning route (Base C 75.0; Equal C 75.0; SDG priority C 82.5; Cost priority C 80.0; Accessibility & demand priority B 69.4 vs C 67.5; Demand-led B 74.4 vs C 65.0); (4) weight sliders allowing change from 30/25/25/20 with live ranking preview (illustrated with base state) and sensitivity line chart (Resource Efficiency weight 0%–60%) marking crossover ≈11.9%; (5) “Robustness note: Ratio-to-Best check puts Route B narrowly first (97.7 vs 94.7) — treat as trade-off/limitation”; (6) buttons “Reset to base weights”, “Export summary”, audit trail note “Data source: BIT30303 dataset template; model v1.0; weights logged”.
- **Labels/callouts:** ① recommendation & score; ② reasons/trade-offs; ③ scenario table; ④ weight controls/sensitivity chart; ⑤ robustness note; ⑥ export/audit footer.

### 10.4 Screen flow diagram (for report Figure and mock-up navigation)

```text
[ Screen 1: Problem Overview & Data Summary ]
                |
                v
[ Screen 2: Demographic & Passenger-Demand Analysis ]
                |
                v
[ Screen 3: Route Alternatives & Comparison ]
                |
                v
[ Screen 4: Criteria, Weights, Scores & Ranking ] <----------+
                |                                            |
                v                                            |
[ Screen 5: Resource-Efficiency & SDG 12.2 Evaluation ]       |
                |                                            |
                v                                            |
[ Screen 6: Recommendation & What-if / Scenario Comparison ]-+
        |  (change weights / reset)                         |
        v                                                    |
   Export summary (mock-up toast) ----------------------------+

Sidebar allows direct navigation to any screen; Back/Next buttons follow the numbered flow.
```

### 10.5 Usability and labelling checklist (aim: 8/8 marks)

**Table 10.2 — Mock-up quality checklist**

| # | Checklist item | How to show it |
|---|---|---|
| 1 | Every screen has a clear number, title and one-line purpose. | “Screen 4 — Criteria, Weights, Scores & Ranking” in top-left of canvas. |
| 2 | Numbered callout labels with legend on each screen. | Circled numbers next to UI components; legend text below screen. |
| 3 | Consistent global frame and navigation. | Same header, sidebar, footer and route colour coding across all 6 screens. |
| 4 | Show units and scoring direction. | “(L/pax) ↓ lower is better”, “(pax/day) ↑ higher is better”, “RM/pax”, “%”. |
| 5 | Show weight-sum validation / constraints. | Green “Total = 100% ✓” next to weight inputs; error state example optional. |
| 6 | Clear hierarchy and readability. | Large KPI numbers, short card labels, generous spacing, readable font sizes, high contrast. |
| 7 | Explain the model, not just results. | Formula/help card on Screen 4; baseline and normalisation notes on Screen 5. |
| 8 | Recommendation with justification and trade-offs. | Screen 6 shows why C wins, evidence numbers, and what worsens/what improves. |
| 9 | Honest disclaimers. | Synthetic dataset + modelled estimate disclaimer in footer on every screen. |
| 10 | Usability feedback states. | Selected route highlight, active nav item, hover/disabled/button states, success toast after export (mock-up). |
| 11 | Accessibility. | Colour paired with text/icons, contrast ratio ≥4.5:1 for body text, labels on all icons, alt-text notes in slide/report. |
| 12 | Report-ready exports. | Export each screen at 300 DPI PNG; label filenames like Figure4_Screen1_Overview.png; include figure captions and callout legend. |

### 10.6 Consistency rules for mock-up team

- Use **default base-case numbers** in all mock-ups: Route C 75.00, Route B 54.44, Route A 6.86; fuel/pax A 0.06429, B 0.06528, C 0.06094; cost/pax A 0.44643, B 0.44444, C 0.43750; SDG changes vs A: fuel/pax −5.2%, cost/pax −2.0%, passengers +14.3%, population +12.9%, total fuel +8.3%, operating cost +12.0%.
- If the report team changes weights or the baseline, update screens to the new final numbers and note the model version/date. Do not mix numbers from different scenarios without labelling them.
- Assign each screen a figure number matching the report (e.g., Figure 4a–4f or Figures 4–9) and include the mock-up images plus one-page callout legend in the deliverables.
- Do not depict features that would imply a programmed prototype/database (e.g., live login, real-time GPS, database connections); keep it clear these are static interface mock-ups.

## 11. Presentation & Video Pitch Notes (10 marks)

The presentation pitch is worth 10 marks: clear explanation and appearance (4), team participation — voice of all members (4), communication and teamwork (2). Every one of the 10 members must speak in the video. Suggested structure (~10–12 minutes, about 1 minute per member):

**Table 11.1 — Suggested 10-member pitch flow**

| Member | Segment | Content / numbers to mention | Source |
|---|---|---|---|
| 1 | Opening & problem | Course/project title, SDG 12.2 target, decision question, why route choice needs trade-offs. | Sections 1–2, 4.1 |
| 2 | Objectives, scope & users | No coding; static mock-ups + spreadsheet model; intended users/stakeholders; dataset honesty. | Sections 2, 4.2–4.3 |
| 3 | Dataset & preparation | 12 zones, 285,000 pop, 113,000 peak-hour pax; 3 routes; derived fuel/pax & cost/pax; illustrative data caveat. | Section 3 |
| 4 | Criteria & weights | Four criteria, directions, 30/25/25/20 justification, why Min–Max normalisation. | Section 4.4–4.5 |
| 5 | Model calculation | Show formulas/worked score; weighted totals: C 75.00, B 54.44, A 6.86; rank 1/2/3. | Section 5.1–5.4 |
| 6 | Why Route C & alternative comparison | C best efficiency/cost; B strongest demand/access; A lowest; interpret contributions. | Sections 5.4, 6.2–6.4 |
| 7 | SDG 12.2 evidence & trade-offs | Fuel/pax −5.2%, cost/pax −2.0%, pax +14.3%, pop +12.9% vs A; total fuel +8.3%, cost +12.0%; vs B −17% fuel/pax −6.6% but coverage trade-offs; limitations. | Section 6 |
| 8 | Scenario & sensitivity analysis | C wins 4/6; B wins coverage/demand scenarios; threshold ≈11.9% resource weight; Ratio-to-Best check puts B narrowly first (97.69 vs 94.66) — disclosed limitation. | Section 7, 5.6 |
| 9 | DSS mock-ups walkthrough | Show Screens 1–6: purpose, key components, interaction flow, usability features; no programmed prototype. | Section 10 |
| 10 | Conclusion, limitations & recommendation | Recommend Route C under base weights/Min–Max for SDG 12.2 efficiency; B runner-up if coverage priority; future data (APC, capacity, kWh, timetable); thank you. | Sections 1, 6.6, 9.4 |

- **Slides:** keep text minimal, use consistent colours/route coding, include one chart per key result (weighted scores bar, fuel/pax bar, sensitivity line, scenario table), include a mock-up collage; show data disclaimer on data/results slides.
- **Video:** clear audio, quiet room, record in landscape, show faces/voices of all 10 members; rehearse hand-offs between segments; confirm URL is viewable by lecturer (test in incognito/another account) and paste it in the submission.
- **Teamwork cue:** introduce each speaker by name, use consistent vocabulary (“fuel per passenger”, “weighted score”, “baseline Route A”), end with one unified recommendation.

## 12. Assumptions, Limitations and Academic Integrity

**Table 12.1 — Consolidated assumptions and how to state them**

| Assumption / limitation | How to phrase in report / slides |
|---|---|
| Dataset is illustrative/synthetic from the course template | “The analysis uses the illustrative dataset provided in the BIT30303 SDG 12 dataset template; it is treated as synthetic/illustrative data rather than official statistics.” |
| Weights 30/25/25/20 are starting values from brief | “Weights follow the assignment brief’s illustrative example; they reflect the primacy of resource efficiency for SDG 12.2, with demand, accessibility and cost as balancing criteria. Alternative weight profiles are tested in Section [scenarios].” |
| Demand within vehicle capacity | “Passenger demand is assumed to be within available vehicle capacity because the dataset does not provide occupancy or capacity data; overcrowding remains a limitation.” |
| Derived metrics assume supplied totals are daily and complete | “Fuel per passenger and cost per passenger are computed from the supplied daily totals; no additional trips, vehicle types or cost components are assumed.” |
| Min–Max scoring sensitivity | “Min–Max normalisation amplifies differences when ranges are small; a Ratio-to-Best check reverses the top two alternatives (B 97.69 vs C 94.66), so conclusions should be read with this normalisation sensitivity in mind.” |
| Fuel-only resource proxy | “Fuel use is used as a proxy for resource consumption; electricity, life-cycle emissions and vehicle technology mix are not included.” |
| No verified real-world SDG impact | “The result is a modelled estimate from illustrative data and indicates potential direction; it does not claim verified real-world SDG 12.2 impact.” |

- **Academic integrity:** write in your own words; cite every source; do not copy text from the template, web pages or other groups; do not fabricate data sources or references; use the dataset as provided and label its illustrative/synthetic nature; follow UTHM/university academic misconduct rules.
- **AI/tools note:** if your course requires declaring AI assistance, state how tools were used for drafting/formatting/calculations and ensure all content is verified and owned by the group.

## 13. Submission Checklist and Next Steps

### 13.1 Deliverables checklist

**Table 13.1 — Final submission checklist (~21 December 2026)**

| ✓ | Deliverable / check | Owner / evidence |
|---|---|---|
| ☐ | Report 10–15 pages in AITCS format (A4, 1-inch margins, TNR 11, numbered headings, captions, IEEE refs ≥7 dated 2021–2026, Related Work 2020–2025). | Report Team / Group 1 |
| ☐ | Abstract 70–150 words (sample in Section 9.2) + keywords; all authors/affiliation correct. | Report Team |
| ☐ | Methodology explicitly uses Simon Model; Analysis & Design includes flow/flowchart/decision rules and mock-up walkthrough. | Report Team + Mock-up Team |
| ☐ | Results tables and appendix include weighted scores, ranking, SDG comparison, scenario and sensitivity results. | Report Team |
| ☐ | Spreadsheet model submitted: all formulas working, weights sum 100%, ranking C > B > A, SDG indicators, scenarios, sensitivity, method check, results summary; all formula checks OK. | Model Team |
| ☐ | Six labelled mock-up screens exported at high resolution with callout legends; labels/usability checklist completed. | Mock-up Team |
| ☐ | Presentation slides and video pitch URL; all 10 members speak; teams introduced; data disclaimer shown. | Presentation Team |
| ☐ | Consistency check: report numbers = Excel Results_Summary = mock-ups = slides. | All — final review |
| ☐ | Plagiarism/source check, file naming, PDF export, upload confirmation screenshot. | Project Lead / Group 1 |

### 13.2 Workbook QA quick check

**Table 13.2 — Quick workbook verification expected values**

| Check | Expected value (default settings) |
|---|---|
| Model!F10 weight check | OK — weights sum to 100% |
| Model recommended route / score | Route C / 75.00 |
| Model ranking totals | Route C 75.00 (rank 1), Route B 54.44 (rank 2), Route A 6.86 (rank 3) |
| Normalised scores rows 24–27 | A: 22.86, 0, 0, 0; B: 0, 100, 100, 22.22; C: 100, 50, 50, 100 |
| SDG_Indicators baseline Route A vs recommended Route C | Fuel/pax −5.2%; cost/pax −2.0%; total fuel +8.3%; operating cost +12.0%; passengers +14.3%; population +12.9% |
| Scenarios rows 5–10 winners | C, C, C, C, B, B |
| Sensitivity crossover | ≈11.9% Resource Efficiency weight (B below, C above); at 10% B leads 70.00 vs 67.86; at 15% C leads 69.64 vs 66.11 |
| Method_Check totals | Min–Max: C 75.00 > B 54.44 > A 6.86; Ratio-to-Best: B 97.69 > C 94.66 > A 87.35 |
| Formula error check | No #REF!, #VALUE!, #NAME? or #DIV/0! errors; independent recalculation verified. |

### 13.3 Files and handover

- **BIT30303_DSS_Model.xlsx** — complete working workbook with 9 sheets (README, Demographic_Data, Route_Alternatives, Model, SDG_Indicators, Scenarios, Sensitivity, Method_Check, Results_Summary), native charts and data validation.
- **BIT30303_DSS_forReport.docx** — this comprehensive handover document (formatted for printing/reading).
- **BIT30303_DSS_Handover.md** — identical content in Markdown for quick copy/paste and version control.

**Immediate next steps:** (1) Report Team reads Sections 3–7 and 9, drafts report sections using values; (2) Mock-up Team reads Sections 6 and 10, builds six screens with exact default-case numbers; (3) Presentation Team uses Sections 1, 7, 11 and Appendix C to build slides/video; (4) decide as a group whether to keep base weights 30/25/25/20 (recommended for consistency with this pack) or justify different final weights and update all deliverables if changed.

## Appendix A — Formula Cheat Sheet (Exact Excel Formulas)

**Table A.1 — Formulas used in BIT30303_DSS_Model.xlsx**

| Cell | Formula | Notes |
|---|---|---|
| Route_Alternatives!H6 | =IF(E6=0,"",F6/E6) | Fuel per passenger; copy down H6:H8. I = cost/pax, J = passengers/L, K = fuel per 1,000 pax. |
| Model!E10 | =SUM(E6:E9) | Weight sum check; F10 shows OK/ERROR. |
| Model!C24 | =IF($H$15=0,100,($G$15-C15)/$H$15*100) | Min–Max lower-is-better score (Resource Efficiency, A); D24/E24 analog for B/C. |
| Model!C25 | =IF($H$16=0,100,(C16-$F$16)/$H$16*100) | Min–Max higher-is-better score (Passenger Demand, A); similar for Accessibility row 26. |
| Model!C27 | =IF($H$18=0,100,($G$18-C18)/$H$18*100) | Min–Max lower-is-better score (Operating Cost, A). |
| Model!D31 | =C31*$B31 | Weighted contribution; fill across D/F/H using respective score columns. |
| Model!D35 | =SUM(D31:D34) | Total weighted score Route A (F35 B, H35 C). |
| Model!B43 | =INDEX($A$39:$A$41,MATCH(MAX($B$39:$B$41),$B$39:$B$41,0)) | Recommended route text. |
| SDG_Indicators!B16 | =INDEX($B$9:$B$11,MATCH($B$4,$A$9:$A$11,0)) | Baseline value selected in B4; C16 uses B5 for recommended; E16 percentage change. |
| Scenarios!H5 | =$C5*Model!$C$24+$D5*Model!$C$25+$E5*Model!$C$26+$F5*Model!$C$27 | Scenario Route A score; I/J use Model columns D/E. |
| Scenarios!L5 | =IF(K5=H5,"Route A",IF(K5=I5,"Route B","Route C")) | Winning route name. |
| Sensitivity!B5 | =(1-$A5)*25/70 | Derived Demand weight; C5 same for Accessibility; D5 uses 20/70 for Cost. |
| Sensitivity!F5 | =$A5*Model!$C$24+$B5*Model!$C$25+$C5*Model!$C$26+$D5*Model!$C$27 | Route A score at each Resource weight; G/H use columns D/E. |
| Method_Check!C5 | =MIN(Model!$C$15:$E$15)/Model!C15*100 | Ratio-to-Best lower-is-better score; higher-is-better uses value/MAX*100. |
| Results_Summary!C7 | =INDEX(Model!A39:A41,MATCH(LARGE(Model!B39:B41,2),Model!B39:B41,0)) | Runner-up route; C8 margin = C6 − LARGE(...,2). |

## Appendix B — Glossary

**Table B.1 — Key terms**

| Term | Definition |
|---|---|
| Decision Support System (DSS) | An information system (or concept) that helps decision-makers compare options and make structured, evidence-based decisions. |
| SDG 12.2 | UN Sustainable Development Goal target: by 2030, achieve sustainable management and efficient use of natural resources. |
| Baseline | Reference alternative against which a recommendation is compared; default here is Route A (assumed current/standard service). |
| Criterion | A dimension used to judge alternatives (resource efficiency, passenger demand, accessibility, operating cost). |
| Weight | Importance assigned to a criterion; weights in each profile must sum to 100%. |
| Min–Max normalisation | Converts raw criteria with different units to a 0–100 scale: best alternative = 100, worst = 0 (or reverse for cost criteria). |
| Ratio-to-Best | Alternative normalisation: value ÷ max × 100 (benefit) or min ÷ value × 100 (cost); 100 = best, scores remain proportional and above zero. |
| Weighted Scoring Model | Multi-criteria method computing total score = Σ (weight × criterion score), then ranking alternatives. |
| Scenario / what-if analysis | Re-running the model under alternative weights or assumptions to see whether the ranking changes. |
| Sensitivity analysis | Testing how one input (e.g., Resource Efficiency weight from 0%–60%) affects scores/ranking and where a crossover occurs. |
| Simon Model | Decision-making process model: Intelligence (understanding problem/data), Design (options/model), Choice (select), Implementation (use/monitor). |
| Fuel per passenger (L/pax) | Primary resource-efficiency indicator in this study: daily fuel litres ÷ daily passengers. |

## Appendix C — Golden Numbers Quick Card (for mock-ups, slides, report)

**Table C.1 — Default base-case numbers to keep consistent**

| Item | Value |
|---|---|
| Weights | Resource Efficiency 30%; Passenger Demand 25%; Accessibility 25%; Operating Cost 20% (total 100%) |
| Recommended route | Route C — weighted score 75.00 (rank 1); Route B 54.44 (rank 2); Route A 6.86 (rank 3) |
| Normalised Min–Max scores | A: Resource 22.86, Demand 0, Access 0, Cost 0 \| B: 0, 100, 100, 22.22 \| C: 100, 50, 50, 100 |
| Raw efficiency/cost | Fuel/pax: A 0.06429, B 0.06528, C 0.06094 L/pax \| Cost/pax: A 0.44643, B 0.44444, C 0.43750 RM/pax |
| Route totals | A: 180 L, RM1,250, 2,800 pax, 62,000 pop, 12 stops, 18 km \| B: 235 L, RM1,600, 3,600 pax, 78,000 pop, 16 stops, 22 km \| C: 195 L, RM1,400, 3,200 pax, 70,000 pop, 14 stops, 20 km |
| SDG C vs baseline A | Fuel/pax −5.2%; cost/pax −2.0%; passengers +14.3%; population +12.9%; total fuel +8.3%; operating cost +12.0% |
| SDG C vs B | Total fuel −17.0%; fuel/pax −6.6%; cost/pax −1.6%; operating cost −12.5%; passengers −11.1%; population −10.3% |
| Scenario winners | Base C 75.0; Equal C 75.0; SDG priority C 82.5; Cost priority C 80.0; Accessibility & demand B 69.44 (C 67.5); Demand-led B 74.44 (C 65.0) |
| Sensitivity threshold | Route C overtakes Route B at Resource Efficiency weight ≈11.9% under base-proportional allocation; at 10% B leads 70.00 vs 67.86; at 15% C leads 69.64 vs 66.11 |
| Ratio-to-Best check | Route B 97.69 (rank 1) > Route C 94.66 (rank 2) > Route A 87.35 (rank 3) |
| Dataset honesty line | Illustrative/synthetic dataset from BIT30303 SDG 12 dataset template — not official statistics; modelled estimates only. |

— End of handover pack —
