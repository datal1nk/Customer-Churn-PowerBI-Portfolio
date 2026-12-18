# Customer Churn Analysis | Power BI Portfolio

An interactive two-page Power BI report exploring customer churn, segment patterns, support activity, and illustrative retention scenarios using a sample telecom customer dataset.

## Project overview

**Business question:** Which customer segments are most associated with churn, how much monthly billing is associated with churned customers, and where might retention teams investigate first?

The report focuses on descriptive and diagnostic analytics rather than predictive claims. The source is a customer-level snapshot without churn-event dates, so the displayed churn rate is the percentage of records marked as churned, **not a monthly churn rate**.

## Dataset at a glance

Exploratory inspection of `02 Customer Churn-Dataset.xlsx` identified:

| Metric | Value |
|---|---:|
| Customers | 7,043 |
| Churned customers | 1,869 |
| Churned share | 26.54% |
| Monthly charges associated with churned customers | $139,130.85 |

Notable segment patterns:

- Month-to-month contracts: 42.71% churned share.
- Fiber optic service: 41.89% churned share.
- Electronic check payments: 45.29% churned share.
- Customers with 0–6 months tenure: 52.94% churned share.

These are **associations**, not proven causes of churn.

## Report pages

### 1. Churn Overview
- Customer and churn KPIs
- Dynamic category/metric comparison using field parameters
- Churn rate by contract and internet service
- Tenure profile with customer counts and churn rates
- Dynamic summary narrative

<img width="1828" height="1027" alt="Churn Overview Page" src="https://github.com/user-attachments/assets/89931eb2-9c8b-45f9-a4ee-6d29d40ff921" />

### 2. Churn Drivers & Retention Opportunities
- Key Influencers analysis
- Contract-by-internet-service conditional-formatting matrix
- Customer-segment analysis
- What-if retention impact simulator

<img width="1825" height="1024" alt="Churn Drivers and Retention Opportunities" src="https://github.com/user-attachments/assets/4f948f15-3cb5-45ee-8b04-4c1060d5b9bb" />

## Power BI techniques

- Power Query cleaning and tenure grouping
- Explicit DAX measures and filter-context calculations
- Field parameters for dimension and metric switching
- Dynamic visual titles and narrative measures
- Conditional formatting and combo charts
- Key Influencers visual
- Numeric What-if parameter with scenario measures
- TMDL measure documentation using `///` descriptions

See [Measure notes](Customer%20Churn%20Analytics%20Report.SemanticModel/definition/tables/Churn%20Measures%20Table.tmdl) for selected calculations and caveats.

## Data preparation

- Checked customer IDs for duplicates.
- Converted `TotalCharges` to numeric; 11 records contain blank/non-numeric entries and should remain null rather than being assigned invented charges.
- Added tenure bands and sort order.
- Created churn indicators and support-ticket groupings for analysis.

## Important interpretation notes

- **Churn rate** means churned customer records divided by all customer records in filter context. Without churn dates and starting-period population, it is not a period-specific rate.
- **Churned monthly charges** are the sum of `MonthlyCharges` for churned records, not independently verified realized lost revenue.
- **Retention simulator** applies a user-selected hypothetical reduction to the churned cohort. It is not a trained forecast or measured intervention result.
- Key Influencers shows relationships in the data and should not be presented as causal proof.

## Source and credits

- Source supplied for this project: `02 Customer Churn-Dataset.xlsx`, a telecom churn practice workbook. **Verify the original publisher/license before redistributing it.**
- Report development and analysis: Demetri Lales.
