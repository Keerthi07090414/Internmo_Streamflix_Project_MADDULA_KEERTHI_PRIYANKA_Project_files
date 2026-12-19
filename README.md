# StreamFlix Content Analytics — Project Deliverables

**Analyst:** YourName  ·  **Data snapshot:** 1 June 2026  ·  **Prepared:** December 2026

A four-phase analysis of StreamFlix's subscribers, catalogue and viewing behaviour: clean and audit the data, explore it, calculate the business KPIs, then deliver a dashboard and a management report for the CEO.

> **Before you submit:** replace `YourName` in the file names and inside the notebooks, dashboard and report with your own name. Read through the notebooks so you can explain every step, since the brief expects the work to be your own.

---

## 1. What is in this folder

```
StreamFlix_Project/
├── README.md                              <- this file
├── Phase1_DataCleaning_YourName.ipynb     <- Phase 1: load, profile, quality checks, cleaning decisions, 1-page DQ report
├── Phase2_EDA_YourName.ipynb              <- Phase 2: 10 charts + observations (+ seasonality check)
├── Phase3_KPIs_YourName.ipynb             <- Phase 3: 10 KPIs, churn/market/investment insights, cohort retention (bonus)
├── Phase3_kpi_results.json                <- every number from Phase 3 (feeds the dashboard text and the report)
├── Phase4_Dashboard_YourName.xlsx         <- Phase 4: 5-page Excel dashboard with drop-down filters
├── Phase4_Report_YourName.docx            <- Phase 4: 2-page management report for the CEO
├── charts/                                <- 14 PNG charts (10 from Phase 2 + seasonality + 3 from Phase 3)
│   ├── 01_monthly_sessions.png … 10_review_sentiment.png      (Phase 2, charts 1-10)
│   ├── 02b_seasonality_index.png                               (Phase 2, trend-removed seasonality)
│   └── 11_churn_by_plan.png, 12_hours_per_1k_by_genre.png, 13_cohort_retention.png   (Phase 3)
└── html/                                  <- the three notebooks exported to HTML (read them without Jupyter)
```

The six raw CSV files are **not** included. The brief asks that raw data is not shared.

| Brief phase | File | Status |
|---|---|---|
| Phase 1 — Data loading, cleaning, quality report | `Phase1_DataCleaning_YourName.ipynb` | Complete |
| Phase 2 — EDA, 10 charts with observations | `Phase2_EDA_YourName.ipynb` + `charts/` | Complete |
| Phase 3 — 10 KPIs and insights | `Phase3_KPIs_YourName.ipynb` | Complete, plus cohort-retention bonus |
| Phase 4 — Dashboard (5 pages, filters) | `Phase4_Dashboard_YourName.xlsx` | Complete |
| Phase 4 — Report (2-3 pages) | `Phase4_Report_YourName.docx` | Complete (2 pages) |

---

## 2. How to run the notebooks

**Requirements:** Python 3.10+ with `pandas`, `numpy`, `matplotlib`, `jupyter`.

```bash
pip install pandas numpy matplotlib jupyter
```

1. Put the six CSV files (`subscribers.csv`, `titles.csv`, `watch_history.csv`, `ratings.csv`, `reviews.csv`, `watchlist.csv`) in the same folder as the notebooks, or change `DATA_DIR` in the first code cell of each notebook.
2. Run in order: **Phase 1, then Phase 2, then Phase 3.** Use *Kernel > Restart & Run All*. Each takes about a minute.
3. Phase 2 and 3 create the `charts/` folder. Phase 3 writes `Phase3_kpi_results.json`.

All notebooks are saved with their outputs already run, so you can read them without re-running.

The `Phase4_Dashboard` workbook needs **no CSV files or macros**. It runs from the aggregated data inside it.

---

## 3. Headline results

| KPI | Result | Target | Status |
|---|---|---|---|
| Total watch hours | 3,333,468 h | – | – |
| Active rate | 74.7% | > 70% | Met |
| Churn rate | 25.3% | < 30% | Met |
| Average completion rate | 65.3% | > 60% | Met |
| Monthly recurring revenue | $175,869 | – | – |
| ARPU | $15.70 | – | – |
| Avg watch time per active subscriber | 297.7 h | – | see note |
| Watchlist conversion | 46.2% | > 40% | Met |
| Hit concentration (top 10% of titles) | 31.0% of plays | – | – |
| Originals share of watch hours | 27.2% | – | – |

*Note:* the brief divides all hours by *active* subscribers. Churned accounts also have viewing history, so this overstates one person's viewing. Phase 3 shows the alternative (222 h per subscriber who watched).

### Key findings
1. **Plan decides who leaves.** Basic with Ads churns at 34.3% (above the 30% target), Standard 24.1%, Premium 18.1%. Viewing hours do not predict churn. Single-person households (28.5%) and carrier-billing payers are at higher risk.
2. **Originals are poor value for money.** 38% of content spend, 27% of hours: 0.111 hours per $1,000 against 0.186 for licensed content. Horror, Stand-Up and Musical return the least per dollar; Animation the most.
3. **Growth is extreme.** 83% of all sessions fall in the last 12 months. After removing the growth trend there is no meaningful seasonality.
4. **Newer subscriber cohorts retain worse** than older ones (bonus cohort analysis).
5. **Licence risk:** 836 licensed titles show an expiry before the snapshot and 1,535 more expire within 12 months.

---

## 4. Data quality caveats (Phase 1)

The data is structurally clean: no unexpected nulls, no duplicate keys, no orphan foreign keys, all types parse. Three business-logic problems should be quoted alongside the results:

1. **Activity after churn.** About 20% of sessions are dated after the subscriber's `churn_date`, and thousands of accounts flagged inactive were still watching in the last 30 days of data. Churn and per-subscriber figures carry uncertainty. Ratios such as completion and Originals share barely change when these sessions are removed (Phase 3 sensitivity test).
2. **TV Show durations look like whole-series runtimes,** not per-episode, so about 3% of sessions exceed 24 hours. Hours per session are not comparable between Movies and TV Shows. Totals are unaffected.
3. **Weak table links.** Only a tiny share of watchlist entries match a real session, so the `watched` flag cannot be verified. Some licences had already expired at the snapshot date.

Smaller items (duplicate rating/watchlist pairs, `popularity_score` on a 0–100 scale instead of 0–1, `completed` meaning strictly above 90%) are listed with the decision taken for each in Phase 1, section 10.

---

## 5. Assumptions and decisions

- **As-of date is 1 June 2026,** the snapshot date behind `tenure_months`. Licence expiries and cohort retention are measured against it.
- **No rows were deleted.** Suspect rows are flagged and reported instead, so every figure reconciles to the supplied SQL file and the brief's KPI definitions.
- **KPIs follow the brief's formulas exactly.** Where a formula has a weakness, the notebook shows an alternative next to it rather than replacing it.
- **Cohort retention** uses `churn_date`: a subscriber counts as retained at month *k* if they had not churned before sign-up plus *k* months.
- **Seasonality** is measured on 2022–2025 only (full years with real volume) after removing a fitted growth curve.

---

## 6. Using the dashboard (`Phase4_Dashboard_YourName.xlsx`)

| Tab | Page | Filters (yellow cells) |
|---|---|---|
| `1_Engagement` | Watch hours trend, year-over-year, completion, churn | Plan, Genre |
| `2_Content` | Hours and completion by genre, top 10 titles | Type, Plan |
| `3_Subscribers` | Plan mix, age bands, top countries, sign-up trend | Region, Plan |
| `4_Experience` | Devices, rating distribution, review sentiment | Plan, Genre |
| `5_Catalogue` | Originals vs licensed, hours per $1K, licence expiries | Genre, Source |

Click a yellow cell and pick a value (**All** removes the filter). Cards and charts recalculate automatically. Every page has a *Key insights* box that describes the unfiltered view. The `Calc` and `Data_*` tabs hold the tables behind the charts.

**Limits worth knowing:**
- The filters are drop-down cells driving `SUMIFS` formulas, not Excel's built-in slicer buttons, which cannot be created from outside Excel.
- Page 3 uses a ranked bar chart of the top 10 countries instead of a map, for the same reason.
- The "top 10 titles" list responds to the Type filter only.
- Filter results were checked by changing every page's filters, recalculating in LibreOffice, and comparing with independent pandas calculations (20 values, all matching). Open it once in Excel before submitting to confirm the charts display as expected.

---

## 7. Management report (`Phase4_Report_YourName.docx`)

Two pages addressed to the CEO: executive summary with the KPI scorecard, three findings, risks, opportunities and five recommendations. Every number in it is read from `Phase3_kpi_results.json`, so it matches the notebooks and the dashboard.
