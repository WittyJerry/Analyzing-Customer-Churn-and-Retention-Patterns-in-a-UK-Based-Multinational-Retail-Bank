# Veritas Bank: Customer Churn and Retention Analytics

A customer churn analysis for Veritas Bank across the United Kingdom, Germany, and France, covering 10,000 customers. The central result is a validation warning: the strongest apparent churn signals look like post-exit measurement or label leakage, so the project recommends fixing feature timing before any retention targeting or prediction model.

## Business problem

Veritas needed to understand which customers exited, how churn varied by country and segment, and where retention effort should focus, without building campaigns or models on fields that may have been recorded after exit.

## Data and grain

- **Customers:** 10,000, matched one-to-one across two workbooks
- **Grain:** one row per customer
- **Quality:** no missing values, duplicates, or unmatched IDs; surnames omitted
- **Dates and currency:** not supplied

## Tools

- **SQL / SQL Server:** setup, quality checks, views, and segment analysis
- **Power BI:** churn and demographics dashboards with DAX measures
- **Python:** validation, association testing, and leakage checks
- **Excel:** workbook reconciliation and segment summaries

## Method and definitions

- Reconciled the two source workbooks at customer grain before calculating churn.
- Defined churn as exited customers divided by all customers in each segment, with denominators stated.
- Compared churn by country, age band, tenure, balance group, product count, card status, and activity status.
- Measured association strength with Cramer's V rather than relying on percentage differences alone.
- Audited card and activity flags against exit status to test for leakage before recommending targeting.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Customers | 10,000 | Matched customer grain |
| Exited | 1,385 = 13.85% churn | Share of all customers |
| Retention | 86.15% | Customers not exited |
| Germany churn | 18.06% | Within-country share |
| France churn | 17.52% | Within-country share |
| United Kingdom churn | 9.93% | Still the most exits, 498 |
| Inactive, no credit card | 1,385 / 1,781 = 77.77% exited | Contains every exit in the data |
| Zero-balance churn | 829 / 4,174 = 19.86% | Within zero-balance group |
| One-product churn | 13.83% | Versus 13.90% for two products |
| Card status association | Cramer's V = 0.637 | Strongest association, leakage suspected |
| Activity association | Cramer's V = 0.413 | Second strongest, leakage suspected |

- Germany and France churn at higher rates than the United Kingdom, 18.06% and 17.52% versus 9.93%, although the United Kingdom still contributes the most exits at 498.
- All 1,385 exits are inactive customers without a credit card, and active members and card holders show zero exits. That pattern suggests the flags may have been reset after exit, which is label leakage, not a retention lever.
- Zero-balance customers churn at 19.86%, and exited customers hold lower mean balances than retained customers. Balance units and currency are unknown, so this is not lost-revenue evidence.
- Product count shows no retention signal: one-product churn is 13.83% and two-product churn is 13.90%, nearly identical.

## Dashboard

![Veritas Bank dashboard view 1, customer demographics and segmentation](Veritas_View_1_Updated.png)

![Veritas Bank dashboard view 2, customer churn analysis](Veritas_View_2_Updated.png)

The Power BI dashboards present customer demographics, churn by segment, and the activity and card-status validation issue for leadership review.

## Recommendations

1. Confirm with data owners whether activity and card flags were reset after exit, and rebuild features using only pre-exit dated values.
2. Do not deploy a churn prediction model or card-led retention campaign from this extract until feature timing is validated.
3. Review Germany and France retention drivers with dated behavioural data, since country differences are real in this snapshot but unexplained.
4. Add exit dates, balance currency, and profitability fields before estimating churn value or campaign ROI.

## Limitations and what was not claimed

- No claim that holding a card or being active prevents churn; both fields are leakage-suspect.
- No annual churn rate, customer lifetime value, or ROI, because dates, currency, and profitability were not supplied.
- No predictive model is recommended from this data without pre-exit dated features and a temporal holdout.
- Segment differences are descriptive associations, not proven churn causes.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| Churn | Exited customers, divided by all customers in the segment |
| Retention | Customers not exited, divided by all customers |
| Zero-balance customer | Customer with a recorded balance of zero |
| Label leakage | Feature recorded after the outcome, inflating apparent prediction |
| Cramer's V | Association strength between categorical fields, from 0 to 1 |

## Data-quality checks

- One-to-one reconciliation of 10,000 customers across two workbooks.
- Missing-value, duplicate, and unmatched-ID checks with surnames omitted.
- Segment denominator verification for country, balance, and product groups.
- Leakage audit cross-tabulating exit status against activity and card flags.
- Association testing with Cramer's V for card status, activity, balance group, and country.

## Deliverables

- SQL Server setup, quality, view, and analysis scripts.
- Power BI churn and demographics dashboards with DAX measures.
- Python validation and association analysis.
- Segment summary, data dictionary, and business insights report.

## How to read these results

Read country and balance differences as descriptive segment patterns. Read card and activity results as a data-timing warning: until pre-exit feature values are rebuilt, those fields must not drive targeting, offers, or models.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
