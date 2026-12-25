# Datasets

Curated financial and corporate datasets extracted directly from primary SEC EDGAR filings (`10-K`, `10-Q`, `8-K`) and official exchange / investor relations disclosures.

## Available Datasets

### 1. Publicly Traded Newspaper Subscribers (`newspapers/`)
Historical quarterly/semi-annual subscriber datasets for major publicly traded newspaper publishers, aligned to calendar quarters with full methodology notes.

| File | Coverage | Description |
|---|---|---|
| [`all_public_newspapers_subscribers_2011_2026.csv`](newspapers/all_public_newspapers_subscribers_2011_2026.csv) | `2011-Q2`–`2026-Q3` | Unified long-format table (362 rows, 11 series) combining NYT, News Corp (WSJ, Barron's, Dow Jones, AU, UK), USA TODAY Co. (fka Gannett), Lee Enterprises, RCS MediaGroup, and Nine Publishing |
| [`nyt_quarterly_subscribers_2011_2026.csv`](newspapers/nyt_quarterly_subscribers_2011_2026.csv) | `2011-Q2`–`2026-Q3` | The New York Times quarterly digital-only, print, total subscribers & ARPU |
| [`nyt_annual_print_circulation_1989_2020.csv`](newspapers/nyt_annual_print_circulation_1989_2020.csv) | `1989`–`2020` | The New York Times historical annual weekday & Sunday print circulation |
| [`newscorp_quarterly_subscribers_2015_2026.csv`](newspapers/newscorp_quarterly_subscribers_2015_2026.csv) | `2015-Q2`–`2026-Q3` | News Corp (`NWSA`): WSJ, Barron's Group, Dow Jones Total, News Corp Australia, The Times & Sunday Times UK |
| [`usa_today_gannett_quarterly_subscribers_2018_2026.csv`](newspapers/usa_today_gannett_quarterly_subscribers_2018_2026.csv) | `2018-Q4`, `2019-Q4`–`2026-Q3` | USA TODAY Co. (`TDAY`, fka Gannett): domestic USA TODAY Media, UK Newsquest, total & monthly ARPU |
| [`lee_enterprises_quarterly_subscribers_2019_2026.csv`](newspapers/lee_enterprises_quarterly_subscribers_2019_2026.csv) | `2019-Q1`–`2026-Q3` | Lee Enterprises (`LEE`) quarterly digital-only paid subscribers |
| [`international_public_newspapers_subscribers_2020_2026.csv`](newspapers/international_public_newspapers_subscribers_2020_2026.csv) | `2020-Q1`–`2026-Q3` | RCS MediaGroup (`BIT: RCS` — *Corriere della Sera*, *Gazzetta*, *El Mundo*, *Expansión*) and Nine Publishing (`ASX: NEC`) |

---

*Upcoming: `sp500_headcount/` — 20-year annual employee headcount history across all S&P 500 constituents (2006–2026).*
