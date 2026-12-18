# Customer Churn Analysis | Power BI Portfolio

An interactive two-page Power BI report exploring customer churn, segment patterns, support activity, and illustrative retention scenarios using a sample telecom customer dataset.

> **Status:** In progress. The screenshots and Power BI project files will be added as the report is finalized.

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

![Churn Overview screenshot to be added](assets/screenshots/churn-overview.png)

### 2. Churn Drivers & Retention Opportunities
- Key Influencers analysis
- Contract-by-internet-service conditional-formatting matrix
- Customer-segment analysis
- What-if retention impact simulator

![Churn Drivers screenshot to be added](assets/screenshots/churn-drivers.png)

## Power BI techniques

- Power Query cleaning and tenure grouping
- Explicit DAX measures and filter-context calculations
- Field parameters for dimension and metric switching
- Dynamic visual titles and narrative measures
- Conditional formatting and combo charts
- Key Influencers visual
- Numeric What-if parameter with scenario measures
- TMDL measure documentation using `///` descriptions

See [Measure notes](docs/measures.md) for selected calculations and caveats.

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

## Repository structure

```text
Customer-Churn-PowerBI-Portfolio/
├── README.md
├── .gitignore
├── assets/
│   └── screenshots/       # Exported report images
├── data/                  # Dataset provenance notes; no raw dataset by default
├── docs/
│   ├── data-dictionary.md
│   └── measures.md
├── powerbi/               # Add actual .pbip/.Report/.SemanticModel from Desktop
└── theme/                 # Optional theme JSON exported from report
```

## Open the report

1. Download or clone this repository.
2. Once included, open the `.pbip` file in the `powerbi/` directory using Power BI Desktop.
3. Update source paths to point to a **locally obtained, permitted copy** of the sample dataset and refresh.

**Note:** No working PBIP/PBIX file has been included in this starter repository bundle. Do not create fake `.pbip`, `.pbix`, or TMDL files as placeholders.

## Source and credits

- Source supplied for this project: `02 Customer Churn-Dataset.xlsx`, a telecom churn practice workbook. **Verify the original publisher/license before redistributing it.**
- Report development and analysis: Demetri Lales.

## Next steps

- [ ] Export and add screenshots to `assets/screenshots/`.
- [ ] Save the real report as a Power BI Project (.pbip) and add the generated project files under `powerbi/`.
- [ ] Add the finalized measure TMDL and optional report theme.
- [ ] Test opening/refreshing the checked-in project on another machine.
- [ ] Update this README to reflect the finished report and any additional visuals.
