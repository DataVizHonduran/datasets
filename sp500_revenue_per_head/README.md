# S&P 500 20-Year Annual Revenue & Revenue-per-Employee Dataset (FY2006–FY2026)

Audited 20-year annual revenue (USD) and calculated **Annual Revenue per Employee** across the S&P 500, combining SEC EDGAR XBRL `companyfacts` (`FY2007–FY2026`, sector-aware across operating firms, bank net revenue, insurers, REITs, and utilities), anchor-validated HTML Consolidated Statements of Operations (`FY2006–FY2008`), and Form `10-12B/A` Combined Statements of Operations for 2026 spin-offs (`HONA`, `VYLR`).

## Files

| File | Rows | Description |
|---|---|---|
| [`sp500_revenue_and_rev_per_head_20yr_2006_2026.csv`](sp500_revenue_and_rev_per_head_20yr_2006_2026.csv) | 8,766 *(8,642 matched with USD revenue = 98.59%)* | Master long-format dataset (company × fiscal year) with `headcount`, `annual_revenue_usd`, `annual_revenue_musd`, `revenue_per_employee_usd`, `revenue_source`, `revenue_xbrl_tag`, `headcount_basis`, and SEC `filing_url` |
| [`sp500_rev_per_head_wide_2006_2026.csv`](sp500_rev_per_head_wide_2006_2026.csv) | 500 | Wide matrix of **Annual Revenue per Employee (USD)** (`FY2006`–`FY2026`) with latest revenue, headcount, full-span % change, and CAGR |
| [`sp500_annual_revenue_wide_2006_2026.csv`](sp500_annual_revenue_wide_2006_2026.csv) | 500 | Wide matrix of **Annual Revenue (USD Millions)** (`FY2006`–`FY2026`) across all 500 unique S&P 500 constituents |

## Methodology Notes
- **Apples-to-Apples Filing Match:** Where available, revenue is matched to the exact same `10-K`/`20-F` filing accession as that year's headcount so corporate spin-offs (e.g., GE → GEHC/GEV, IBM → Kyndryl, 3M → Solventum) do not mismatch restated continuing-operations revenue against pre-spin total headcount.
- **Sector-Aware Revenue Definitions:** Banks use canonical Total Net Revenue (`RevenuesNetOfInterestExpense` or `Net Interest Income + Noninterest Income`); insurers and REITs use total `Revenues` / lease revenue rather than ASC 606 ancillary-fee subsets.
- **Cross-Validation Audit:** Computing `Revenue / Headcount` identified and corrected 100+ subtle scale, part-time-only, and subsidiary false positives across both datasets.
