# AML Transaction Monitoring & Suspicious Activity Report (Excel)

Rule-based transaction monitoring built fully in Microsoft Excel. I reviewed 10,000 synthetic bank transactions, flagged suspicious ones with 4 red-flag rules, ranked every alert by risk score, and wrote up the top case as a suspicious activity report.

![Results overview](aml_results_overview.png)

> **Status (Nov 2026):** the data, rules and results below are final. The finished Excel workbook with the dashboard is being rebuilt and will be added to this repo.

> **How this was built:** with AI assistance. AI tools (such as Claude, ChatGPT or Gemini) helped with the code, formulas, data and documentation. Author: Salil Gokhale.

## Results

| Measure | Value |
|---|---|
| Transactions reviewed | 10,000 (500 customers, Jan-Dec 2025) |
| Alerts raised | 1,026 (10.3%) |
| High / Medium / Low priority | 201 / 473 / 352 |
| Alerted amount | Rs 28.37 crore |
| Structured cash deposits detected | 157 (across 55 customers) |
| Data issues cleaned | 60 duplicate rows, about 1,000 inconsistent text entries |

## Problem

A bank cannot manually check every transaction. An analyst needs a way to pick out the few that look suspicious and decide which ones to look at first.

## What I did

1. **Cleaned the data**: removed 60 duplicate rows and fixed inconsistent text with TRIM and PROPER.
2. **Linked customer and country details** with VLOOKUP and IFERROR (declared income, KYC risk, country risk level).
3. **Applied 4 red-flag rules**, with all limits kept on one Rules sheet so they can be tuned:
   - Large cash: cash deposit or withdrawal of Rs 1,00,000 or more
   - High-risk country: counterparty country marked High in the country risk table
   - Structuring: two or more cash deposits by the same customer between Rs 85,000 and Rs 99,999 (COUNTIFS)
   - Income mismatch: amount more than 3 times the customer's declared monthly income
4. **Scored and ranked alerts**: weighted risk score, then High / Medium / Low priority using nested IF.
5. **Built a dashboard**: 5 PivotTables and charts, slicers and a timeline connected to all pivots.
6. **Wrote a suspicious activity report** for the top structuring case, with 4 recommendations.

## Key findings

- 201 of 1,026 alerts were High priority, which means two or more red flags on the same transaction. These go first.
- Structuring was only visible at customer level. Each deposit on its own looked like a Medium alert; the pattern appeared when deposits were counted per customer.
- High-risk country was the most common rule hit (512), followed by income mismatch (291), large cash (280) and structuring (157).

## Excel features used

Remove Duplicates, Sort and Filter, Excel Tables, Freeze Panes, TRIM, PROPER, named ranges, Data Validation, VLOOKUP, IFERROR, IF / AND / OR, nested IF, COUNTIF, COUNTIFS, SUMIF, SUMIFS, AVERAGEIFS, Conditional Formatting, Data Bars, PivotTables with date grouping and Top 10 filter, PivotCharts, Slicers, Timeline, Report Connections, Paste Special, Protect Sheet.

## Files

| File | What it is |
|---|---|
| `AML_Transaction_Monitoring_Salil.xlsx` | The finished workbook with dashboard (to be added) |
| `AML_Transaction_Monitoring_RAW.xlsx` | The raw data before cleaning |
| `aml_results_overview.png` | Results chart |

## Project history

- **Feb 2026**: first version on 20 transactions with 3 red flags (sheet `Pilot_20`): 11 alerts (55%), 5 escalated.
- **Nov 2026**: scaled the same logic to 10,000 transactions, added the income mismatch rule, risk scoring, table-driven rules and the dashboard.

## Important notes

- **All data is synthetic.** It was generated for practice. No real customers or bank data.
- **Limits and country risk levels are project assumptions**, not legal thresholds or an official regulator list.
- Real banks use dedicated monitoring software. This project is built in Excel to show the logic clearly.

## Author

Salil Gokhale · [LinkedIn](https://www.linkedin.com/in/salil-gokhale-analytics) · [GitHub](https://github.com/Salil360-cyber)
