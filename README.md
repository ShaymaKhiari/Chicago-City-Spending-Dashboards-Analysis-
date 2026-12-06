# Chicago City Spending – Power BI Dashboard

**Is Chicago's contract spending on track?** This Power BI dashboard combines the City of Chicago's payments, contracts and budget for 2025–2026. It shows the City's budget office where spending is growing faster than the budget, which contracts are close to their limit, and how dependent the City is on its largest vendors.

> Final project – *Data Visualization & Dashboard Design*, Tunis Business School (University of Tunis), 2026–2027
> Instructor: Ghada Ben Belgacem

![Overview page](screenshots/overview.png)

## Key findings (data up to 25 November 2026)

| Question | Answer |
| --- | --- |
| Is spending growing faster than the budget? | **Yes.** $5.22bn paid in 2026, +7.8% vs the same date in 2025. Operating contracts grew **+5.2%** while the recurring budget fell **−1.7%**: a gap of **+6.9 points**. 11 of 29 departments grow 2+ points faster than their budget. |
| Which contracts are running out of room? | **1,133 contracts** approved since 2025 have used 90% or more of their award (18% of 6,306 capped contracts, worth **$449M**). |
| Is the City dependent on a few vendors? | The 10 largest vendors receive **27.7%** of procurement spending, up from **22.1%** a year earlier (+5.6 points). |

**Recommended actions**
1. Ask the departments growing fastest above their budget to explain or re-forecast before year-end.
2. Start re-procurement now for the 1,133 contracts near their limit.
3. Set a review trigger if the top-10 vendor share keeps rising.

## Data

Three open datasets from the [City of Chicago Data Portal](https://data.cityofchicago.org), loaded live through the portal's CSV API:

| Dataset | Portal ID | In the model |
| --- | --- | --- |
| Payments | `s4vu-giwb` | FactPayments – 124,894 payment lines, $10.6bn |
| Contracts | `rsxa-ify5` | DimContract – 90,693 contracts · DimVendor – 14,418 vendors |
| Budget Ordinance 2025 / 2026 | `t59y-fr3k` / `6694-f78c` | FactBudget – 4,167 non-salary lines |

No personal data: vendor addresses and contract PDF links were removed.

## How it was built

**1. Power Query (cleaning)**
- ≈189,300 contract revisions grouped into one row per contract; text amounts converted; department names standardised with a mapping table
- Direct vouchers and duplicate lines removed; 376 reversals and 16 orphan payments flagged
- Salaries, pensions, debt and reserves removed from the budget; one-off recovery funds flagged
- **Spend Class** rule: only *Operating* spending is compared with the budget (benefits, capital projects and pass-through payments are funded elsewhere)

**2. Data model**
- Star schema: 2 fact tables (FactPayments, FactBudget), 4 dimensions (Contract, Vendor, Department, Date)
- 6 one-to-many, single-direction relationships
- Marked date table with a Year → Quarter → Month hierarchy

**3. DAX (56 measures)**
- Time intelligence: `TOTALYTD`, `SAMEPERIODLASTYEAR` (last year stopped on the same day)
- Budget comparison: Growth Gap = operating growth − recurring budget growth
- Concentration: top-10 vendor share with `TOPN` + `REMOVEFILTERS`, vs the same date last year
- Utilisation: contracts near their award, with `TREATAS` for the department filter
- Every headline number was recomputed independently; the raw 2026 budget ($18.67bn) matches the published figure within 0.3%

**4. Report**
- 4 pages + drill-through + tooltip page; slicers, reset bookmark, navigation buttons
- One grid, one green palette (coral = needs attention), one font family; every KPI card has a comparison

| Contracts | Vendors & departments |
| --- | --- |
| ![Contracts page](screenshots/contracts.png) | ![Vendors page](screenshots/vendors.png) |

## Repository contents

| Folder | File |
| --- | --- |
| `dashboard/` | `ChicagoSpending_M4_Final.pbix` – the Power BI report (Power BI Desktop 2.159 or later) |
| `report/` | `ChicagoSpending_M4_ProcessDocument.pdf` – process document (data quality, Power Query steps, model, all measures, design decisions) |
| `presentation/` | `ChicagoSpending_M4_Presentation.pptx` – 10-minute presentation |
| `screenshots/` | Page screenshots used in this README |

## Team

Shayma Khiari · Ameni Jabeur · Amina Romdhane · Achref Khaled

## Limitations

- Data refreshes live from the portal, so figures may move slightly after 25 November 2026.
- Spend Class uses keyword rules and is approximate.
- Contract utilisation covers capped contracts approved since 2025.
