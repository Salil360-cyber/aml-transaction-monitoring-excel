# AML Transaction Monitoring & Suspicious Activity Report (Excel)

Rule-based transaction monitoring built fully in Microsoft Excel. I reviewed 10,000 synthetic bank transactions, flagged suspicious ones with 4 red-flag rules, ranked every alert by risk score, and wrote up the top case as a suspicious activity report.

![Results overview](aml_results_overview.png)

> **How this was built:** with AI assistance. AI tools (such as Claude, ChatGPT or Gemini) helped with the code, formulas, data and documentation. Author: Salil Gokhale.

## Results

| Measure | Value |
|---|---|
| Transactions reviewed | 10,000 (500 customers, Jan-Dec 2025) |
| Alerts raised | 1,026 (10.3%) |
| High / Medium / Low priority | 201 / 473 / 352 |
| Alerted amount | Rs 28.37 crore |
| Structured cash deposits detected | 157 (across 55 customers) |
| Data issues cleaned | 60 duplicate rows, 1,725 text entries with extra spaces or wrong capitals (Txn_Type and Country, counted on the raw rows) |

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
4. **Scored and ranked alerts**: weighted risk score (large cash 1, high-risk country 2, structuring 2, income mismatch 1 point), then High (3+), Medium (2) and Low (1) priority using nested IF. The weights and cut-offs are on the Rules sheet.
5. **Built a dashboard**: results, rule hits, priority split, monthly alerts and top customers, all as COUNTIF / SUMIF / INDEX-MATCH formulas, with 3 charts.
6. **Wrote a suspicious activity report** for the top structuring case, with 4 recommendations.

## Key findings

- 201 of 1,026 alerts were High priority (score 3 or more, which means two or more red flags on the same transaction, except large cash + income mismatch together, which scores 2 and stays Medium). These go first.
- Structuring was only visible at customer level. Each deposit on its own looked like a Medium alert; the pattern appeared when deposits were counted per customer.
- High-risk country was the most common rule hit (512), followed by income mismatch (291), large cash (280) and structuring (157).

## Excel features used

Remove Duplicates, Sort and Filter, Freeze Panes, TRIM, PROPER, VLOOKUP, IFERROR, INDEX / MATCH, IF / AND / OR, nested IF, COUNTIF, COUNTIFS, SUMIF, SUMIFS, SUMPRODUCT, LARGE, Conditional Formatting, Data Bars, charts. All limits and weights sit in one Rules sheet.

## Files

| File | What it is |
|---|---|
| `AML_Transaction_Monitoring_Salil.xlsx` | The finished workbook: Rules, cleaned Transactions with flags and score, Cleaning_Log, Dashboard, SAR, Pilot_20 (about 111,000 formulas, no errors) |
| `AML_Transaction_Monitoring_RAW.xlsx` | The raw data before cleaning |
| `aml_results_overview.png` | Results chart |

## Project history

- **Feb 2026**: first version on 20 transactions with 3 red flags (sheet `Pilot_20`): 11 alerts (55%), 5 escalated (an alert with 2 red flags, or of Rs 2,50,000 or more).
- **Nov 2026**: scaled the same logic to 10,000 transactions, added the income mismatch rule, risk scoring, table-driven rules and the dashboard.

## Important notes

- **All data is synthetic.** It was generated for practice. No real customers or bank data.
- **Limits and country risk levels are project assumptions**, not legal thresholds or an official regulator list.
- Real banks use dedicated monitoring software. This project is built in Excel to show the logic clearly.

## Author

Salil Gokhale · [LinkedIn](https://www.linkedin.com/in/salil-gokhale-analytics) · [GitHub](https://github.com/Salil360-cyber)
