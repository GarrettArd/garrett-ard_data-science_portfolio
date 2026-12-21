# SBA 7(a) small business lending | Power BI

Across **403,644 approvals totaling $213.13 billion**, the smallest loans had the highest observed charge-off rate. This dashboard lets lending teams explore how approval volume and credit outcomes vary by fiscal year, project state, industry and loan size.

[Open the one-page PDF](SBA_Loan_Portfolio_Analysis.pdf) · [Download the Power BI report](SBA%20Loan%20Portfolio%20Analysis.pbix) · [View the full-size screenshot](SBA_Dashboard.png)

[![SBA lending dashboard showing annual approvals, leading industries and states, charge-off rates by loan size and the distribution of loan statuses](SBA_Dashboard.png)](SBA_Dashboard.png)

## Key business insights

- **Smaller loans had a higher frequency of charge-offs.** Among disbursed loans, 6.05% of those under $50,000 were charged off (3,417 of 56,450), compared with 0.42% of those at or above $1 million (214 of 50,479). Before drawing underwriting conclusions, compare loans of similar age within the same industry and examine dollar losses separately.
- **Approved lending peaked in FY2025.** Approved dollars grew 45.1% from $25.69 billion in FY2022 to $37.29 billion in FY2025, then fell to $32.43 billion in FY2026.
- **Three states accounted for nearly a third of approved dollars.** California, Texas and Florida together represented $69.59 billion, or 32.6% of the total. The dashboard uses the location of the financed project.
- **Hotels and motels led industry approvals.** Hotels and motels excluding casino hotels accounted for $14.92 billion, about 7% of all approved dollars. Full-service restaurants ranked second at $9.95 billion.

## Explore the dashboard

Open the PBIX in Power BI Desktop and select **Portfolio Overview**. Choose **FY2025** to see 78,078 approvals totaling $37.29 billion. Add **California** and **Hotels (except Casino Hotels) and Motels** to narrow the results to 41 approvals. The smallest was exactly $50,000, so the under-$50,000 option drops out of the loan size slicer. Clear the filters to restore the national view.

### Why the charge-off percentages differ

The same 8,202 charged-off loans appear in two calculations. The denominator depends on the question.

| Dashboard metric | Calculation | Result |
| --- | --- | ---: |
| Charge-off rate among disbursed loans | 8,202 ÷ 329,221 loans with a first disbursement date | **2.49%** |
| Charged-off share of all approval records | 8,202 ÷ 403,644 approvals, including cancelled and undisbursed records | **2.03%** |

The rates reflect outcomes recorded through September 30, 2026. Newer loans have had less time to reach charge-off. The SBA withholds some repayment statuses under FOIA, so the dashboard labels `EXEMPT` as **Status Withheld**. Payment performance for those loans is unknown.

## How I resolved 11 CSV import errors

Power Query flagged 11 rows during the initial import. A loan status code such as `EXEMPT` appeared in the bank name column. That mismatch pointed to a parsing problem. All 11 affected records contained a line break inside a quoted `FranchiseName` field.

I changed the `Csv.Document` source step from `QuoteStyle.None` to `QuoteStyle.Csv`. Power Query then treated each multiline franchise name as a single field. Deleting the flagged rows would have discarded part of each affected loan record, including fields used to calculate charge-offs.

| Validation check | Result |
| --- | ---: |
| Physical data lines, excluding the header | 403,655 |
| Embedded line breaks in quoted franchise names | 11 |
| Records verified with Python’s CSV reader | 403,644 with 42 fields each |
| Records loaded into Power BI | 403,644 |

I checked seven Power BI measures against independent Python calculations for each of the seven fiscal years and the overall total. The loan counts, approved dollars, average loan size, disbursed counts, charged-off counts, charge-off rates and average initial interest rates matched at the displayed precision.

## Data and reproducibility

**Source** — [U.S. Small Business Administration 7(a) and 504 FOIA data](https://data.sba.gov/dataset/7a-504-foia). This analysis uses only the **7(a) FY2020–Present** CSV dated **September 30, 2026**, covering FY2020 through FY2026. The SBA updates the files quarterly, so later releases may produce different results.

1. Download the matching CSV and Excel data dictionary from the SBA portal. To refresh the PBIX, point the **Loans** query’s **Source** step to your local CSV.
2. In Power Query, verify quoted line breaks are preserved. Check the source record count before filtering. Keep industry codes as text and divide initial interest rates by 100 before applying percentage formatting.
3. Refresh the report and clear all slicers. Check the five cards against the screenshot. Approved dollars sum gross approvals, average loan size divides those dollars by approval count, and average interest rate is the unweighted mean of available initial rates.
