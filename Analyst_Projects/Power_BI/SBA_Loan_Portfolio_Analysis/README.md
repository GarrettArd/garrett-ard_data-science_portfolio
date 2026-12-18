# SBA 7(a) small business lending | Power BI

Where are SBA-backed loan approvals concentrated, and which groups of loans warrant a closer look at credit risk? This one-page Power BI dashboard will help lending managers compare approval volume, loan size and charge-offs across industries and states.

**Status:** In progress. The source file has been validated independently. The Power BI refresh and dashboard findings are still pending.

## Data source

The [U.S. Small Business Administration](https://data.sba.gov/dataset/7a-504-foia) publishes quarterly loan records and a data dictionary. This project uses the **September 30, 2026** snapshot of the **7(a) FY2020–Present** CSV. It covers SBA 7(a) lending only.

## Data quality and the 11 import errors

The initial Power BI import flagged 11 rows. Loan status codes such as `EXEMPT` appeared in `BankName`, suggesting that values had shifted across columns. I traced all 11 errors to embedded line breaks in quoted `FranchiseName` fields.

I verified the source with Python’s CSV reader. It preserved the multiline names and returned **403,644 records with 42 fields each**. Deleting the error rows would leave the preceding loan records incomplete, potentially dropping their status and charge-off information.

The Power Query fix is to use `QuoteStyle=QuoteStyle.Csv` in the `Csv.Document` source step so that line breaks inside quoted fields stay in the same record.

| Validation check | Result |
| --- | ---: |
| Physical data lines, excluding the header | 403,655 |
| Embedded line breaks in franchise names | 11 |
| Independently verified loan records | 403,644 |
| Power BI refresh before filtering | Pending verification |

## Dashboard questions

- **Lending trends** — How did approval counts, total approved dollars and average loan size change by fiscal year?
- **Portfolio concentration** — Which project states, industries and lenders account for the largest shares of approved dollars?
- **Credit risk** — How do charge-off rates vary by industry and loan size among loans first disbursed in the same year?

## How to interpret the measures

| Measure | Definition |
| --- | --- |
| Approved dollars | Sum of gross approvals. The SBA guarantee is already part of the approved amount. |
| Average loan size | Approved dollars divided by the number of approval records in the same selection. |
| Gross charge-offs | Sum of recorded gross charge-off amounts before recoveries. |
| Charge-off rate by count | Disbursed loans with status `CHGOFF` divided by all loans with a recorded first disbursement date in the same group. |

An approval does not establish that funds were disbursed. Newer loans have also had less time to reach charge-off. Compare groups of similar age and check the number of loans behind each rate. The SBA withholds certain repayment statuses under FOIA, so `EXEMPT` does not establish that payments are current.

## Reproduce the import

1. Download the 7(a) FY2020–Present CSV and the Excel data dictionary from the SBA portal. Use the September 2026 snapshot to reproduce the counts above. Later releases may differ.
2. In Power BI Desktop, choose **Get data → Text/CSV → Transform Data**. Use the dictionary as a reference.
3. Check the quote handling in the **Source** step. Confirm 403,644 rows and 42 columns before removing columns or applying filters.
4. Exclude borrower names and street addresses from the published model. Keep industry codes as text and divide the source interest rates by 100 before formatting them as percentages.
5. Refresh the model and check for remaining errors before reporting results.
