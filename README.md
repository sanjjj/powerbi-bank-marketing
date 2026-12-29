# Bank Term Deposit Campaign Analysis (Power BI)

A Power BI report analyzing a bank's telemarketing campaign for term deposits: which customers subscribe, when, and why.

![Dashboard](dashboard.png)

## Dataset

- **Source:** Bank Marketing dataset (Kaggle, derived from the UCI Machine Learning Repository)
- **Size:** 11,162 calls, 17 columns, no missing values
- **Outcome:** `deposit` (yes/no): whether the customer opened a term deposit
- **Note:** the data has month but no year, so time analysis is month-over-month rather than year-over-year

## Data model

![Star schema](model.png)

I transformed the flat CSV into a **star schema** in Power Query:

| Table | Type | Rows | Purpose |
|---|---|---|---|
| `BankStaging` | Staging (not loaded) | 11,162 | Cleaning and derived columns; feeds all other tables |
| `FactCalls` | Fact | 11,162 | One row per call: balance, duration, campaign, Subscribed flag |
| `DimJobs` | Dimension | 12 | Customer occupation |
| `DimMonth` | Dimension | 12 | Month name + MonthNum (for correct sorting) |
| `DimPrevOutcome` | Dimension | 4 | Outcome of the previous campaign |
| `DimAgeBand` | Dimension | 6 | Age groups + sort key |

**Power Query steps:**
- Added a `Subscribed` flag (1/0) from `deposit`
- Built `AgeBand` with a conditional column (<25, 25–34, 35–44, 45–54, 55–64, 65+)
- Added `MonthNum` with `List.PositionOf` for chronological sorting
- Created dimensions by referencing the staging query and removing duplicates
- Used one-to-many relationships with single-direction filtering, and Sort by Column for months and age bands

## DAX measures

| Measure | Technique |
|---|---|
| `Total Calls` | `COUNTROWS` |
| `Subscriptions` | `SUM` |
| `Conversion %` | `DIVIDE` |
| `Conv % Prior Success` | `CALCULATE` with a filter |
| `Avg Balance (Subscribers)` / `(Non-Subscribers)` | `AVERAGEX` + `FILTER` (iterators) |
| `Conv % vs Overall` | `CALCULATE` + `ALL` (removing filter context) |
| `Running Subscriptions` | Running total with `FILTER(ALL(...))` and `MAX` |
| `Conv % Prev Month` | Previous-period logic with `VAR` |
| `MoM Change` | Month-over-month difference with `IF` / `ISBLANK` |

Example: running total

```DAX
Running Subscriptions =
CALCULATE(
    [Subscriptions],
    FILTER(ALL(DimMonth), DimMonth[MonthNum] <= MAX(DimMonth[MonthNum]))
)
```

## Key insights

1. **Overall conversion is 47.4%** (5,289 of 11,162 calls).
2. **Past success predicts future success.** Customers who said yes to the previous campaign converted at **91.3%**.
3. **Peak call volume converted worst.** May had the most calls (2,824) but the lowest conversion (32.8%). Low-volume months like March, September, October and December converted above 80%.
4. **Age shows a U-shape.** Customers under 25 (73.4%) and 65+ (80.2%) converted best. Ages 35–54 converted lowest (about 42%).
5. **Students (74.7%) and retirees (66.3%)** were the most responsive jobs. Blue-collar workers were the least (36.4%).
6. **Subscribers hold higher balances:** about 1,804 on average, versus about 1,280 for non-subscribers.

## Report features

- KPI cards: Total Calls, Subscriptions, Conversion %, Conv % Prior Success
- Bar chart: Conversion % by job
- Combo chart: monthly call volume vs conversion
- Column chart: Conversion % by age band
- Slicers: previous outcome and age band

## Tools

Power BI Desktop · Power Query (M) · DAX

## Files

- `Banking_Marketing_Analysis.pbix`: the Power BI report
- `dashboard.png`: report screenshot
- `model.png`: star schema screenshot
