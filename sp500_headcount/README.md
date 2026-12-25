# S&P 500 20-Year Employee Headcount Dataset (FY2006–FY2026)

Annual employee headcount extracted directly from primary SEC EDGAR filings (`10-K`, `20-F`, Exhibit 13 Annual Reports, and Form `10-12B/A` Information Statements) across all **500 unique S&P 500 constituents** (503 tickers including dual-class shares `GOOGL/GOOG`, `FOXA/FOX`, `NWSA/NWS`), including **30 stitched predecessor CIKs** for holding-company reorganizations, mergers, and redomiciliations.

## Files

| File | Size | Rows | Description |
|---|---|---|---|
| [`sp500_headcount_20yr_2006_2026.csv`](sp500_headcount_20yr_2006_2026.csv) | 3.2 MB | 8,859 | Long format (company × fiscal year) with `filing_cik`, `is_predecessor_cik`, `period_end`, `filing_date`, `form_type`, `headcount`, `basis`, `source_method`, `confidence`, direct SEC `filing_url`, and verbatim `source_snippet` |
| [`sp500_headcount_wide_2006_2026.csv`](sp500_headcount_wide_2006_2026.csv) | 106 KB | 500 | Wide matrix (all 500 unique companies × `FY2006`–`FY2026`) with `years_covered`, `earliest_headcount`, `latest_headcount`, `pct_change_full_span`, and `cagr_pct` |
| [`sp500_headcount_tough_to_source.csv`](sp500_headcount_tough_to_source.csv) | 52 KB | 192 | Audit report of companies that were difficult to source (holding-company CIK changes, Exhibit 13 incorporated-by-reference filings, 73-archive paginated mega-filers, multi-registrant utility 10-Ks, custom workforce terminology, table-only Human Capital layouts, 2026 spin-offs, and unparsed gaps) |

## Key Coverage & Methodology Notes
- **Coverage:** **8,859 / 9,176** (`96.55%`) of all available annual primary filings across **500 / 500** unique S&P 500 companies.
- **Fiscal-Year Alignment:** Period-ends falling between January 1 and February 15 (e.g., Walmart `2026-01-31`, Home Depot `2026-02-01`) are aligned to `year - 1` (`FY2025`) so calendar-year comparisons stay consistent across all 500 constituents; exact `period_end` is always preserved.
- **No Fabrication:** Unparseable or ambiguous filings (317 of 9,176, or 3.45%) are left blank rather than interpolated and documented in `sp500_headcount_tough_to_source.csv`.
