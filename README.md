# Operations Reporting Project — README

## 1. Project Overview
This project turns a messy raw sales file (`practice-data.csv`) into a clean, reliable Excel workbook (`Clean_Operations_Workbook.xlsx`) with automated validation checks and a regional executive summary.

## 2. Inputs & Synthetic Data Documentation
- **File:** `practice-data.csv` (13 rows, 10 columns, 100% synthetic practice data; no real PII or credentials).
- **Intentional Raw Issues Simulated:**
  - Mixed date formats (`2026-01-05`, `01/12/2026`, `Jan 18 2026`, `2026.02.14`)
  - Currency symbols, commas, and whitespace (`"$1,200.00"`, `"3 "`)
  - Text placeholders in numeric columns (`N/A` in `Units_Sold` for cancelled order `ORD-1005`)
  - Inconsistent capitalization (`south`, `EAST`, `west`)
  - Exact duplicate row (`ORD-1003` repeated at row 14)

## 3. Original-to-Output Workflow
1. **Ingest:** Import `practice-data.csv` unchanged into the `Raw_Input_Data` tab as an audit baseline.
2. **Deduplicate:** Remove exact duplicate rows (`13` raw rows -> `12` unique orders).
3. **Standardize Text:** Convert `Region`, `Product_Category`, and `Status` to Title Case.
4. **Standardize Dates:** Parse all date formats into ISO-8601 (`YYYY-MM-DD`).
5. **Standardize Numerics:** Strip `$`, `,`, `%`, and whitespace; convert `N/A` to `0`; cast to proper integer, float, currency, and percentage types.
6. **Build Clean Output:** Populate `Clean_Data` with live Excel formulas (`Net_Revenue` and `Total_Order_Value`).
7. **Summarize & Validate:** Aggregate regional KPIs in `Executive_Summary` and verify 4 validation test cases in `Validation_Evidence`.

## 4. Assumptions & Limitations
- **Assumptions:** Cancelled orders with `N/A` units (`ORD-1005`) are recorded as `0` units so the order ID remains traceable. All monetary figures are USD.
- **Limitations:** Small synthetic dataset (12 unique records); single-currency only; designed for local/sandbox reproducibility rather than live ERP integration.

## 5. How to Reproduce
1. Place `practice-data.csv` in your working folder.
2. Run the cleaning pipeline (Python `pandas` + `openpyxl`, or replicate the steps in Excel Power Query).
3. Open `Clean_Operations_Workbook.xlsx` and inspect `Validation_Evidence` to confirm all 4 checks show `PASS`.
