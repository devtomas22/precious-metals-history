# Precious Metals Price History — Gold & Silver 1900–2025

Historical gold and silver spot prices in USD per troy ounce, covering 125 years.

## Files

| File | Coverage | Data type |
|------|----------|-----------|
| `data/annual_1900_1962.csv` | 1900–1962, annual | LLM estimate with confidence intervals |
| `data/annual_1963_2023.csv` | 1963–2023, annual | LLM estimate with confidence intervals |
| `data/monthly_verified_2024_2025.csv` | Jan 2024–Dec 2025, monthly | **Verified** — sourced from LBMA via Bullion Trading LLC |

## Data quality

### VERIFIED (2024–2025 monthly)

Monthly average, high, low and date of high/low for every month.  
Primary source: **LBMA Gold Price PM / LBMA Silver Price** fixings, republished by [Bullion Trading LLC](https://learn.bulliontradingllc.com/).

- Gold 2024: https://learn.bulliontradingllc.com/charts/gold-price-in-2024/
- Silver 2024: https://learn.bulliontradingllc.com/charts/silver-price-in-2024/
- Gold 2025: https://learn.bulliontradingllc.com/charts/gold-price-in-2025/
- Silver 2025: https://learn.bulliontradingllc.com/charts/silver-price-in-2025/

Underlying primary source: [LBMA Precious Metal Prices](https://www.lbma.org.uk/prices-and-data/lbma-precious-metal-prices)

### ESTIMATE (1900–2023 annual)

Annual averages generated from LLM training knowledge with 90% confidence intervals (`ci_low`, `ci_high`).  
Confidence interval width reflects how precisely the annual average is known:

- **Zero-width CI** (1900–1932 gold, 1934–1970 gold): legally fixed prices — exact by definition.
- **Narrow CI (~±8–12%)**: quiet markets with well-documented prices (e.g. 1990s bear market).
- **Wide CI (~±15–30%)**: high-volatility years (1979–1981, 2008, 2011) where the annual average is sensitive to intra-year timing.

For research or financial purposes, verify estimates against:
- [Kitco historical charts](https://www.kitco.com/charts/historicalsilver.html)
- [Macrotrends gold history](https://www.macrotrends.net/1333/historical-silver-prices-100-year-chart)
- [LBMA price archive](https://www.lbma.org.uk/prices-and-data/precious-metal-prices)
- [World Bank commodity data](https://www.worldbank.org/en/research/commodity-markets)

## Key historical context

| Period | Event | Impact |
|--------|-------|--------|
| 1900–1933 | Gold Standard | Gold fixed at $20.67/oz |
| 1934–1971 | Bretton Woods | Gold fixed at $35.00/oz |
| Aug 1971 | Nixon Shock | Gold begins free float |
| Jan 1980 | Hunt Brothers peak | Gold $850, Silver $49.45 (all-time high until 2011) |
| Mar 1980 | Silver Thursday | Exchange margin rule change; silver -75% |
| 1999 | BOE gold sales | Gold bear market nadir ~$252 |
| Sep 2011 | Gold record (then) | Gold $1,920; Silver $49.80 |
| Aug 2020 | COVID peak | Gold $2,067 (then all-time high) |
| 2024–2025 | Central bank buying + macro | Gold $4,449 (Dec 2025 high); Silver $74.84 (Dec 2025 high) |

## Column reference

### annual files
- `year` — calendar year
- `gold_approx_usd` / `silver_approx_usd` — mid-point annual average estimate, USD/oz
- `gold_ci_low` / `gold_ci_high` — 90% confidence interval bounds
- `data_type` — `ESTIMATE` or `VERIFIED`
- `notes` — macro event context

### monthly_verified_2024_2025.csv
- `period` — YYYY-MM
- `metal` — `gold` or `silver`
- `avg_usd` — monthly average of daily LBMA fixings, USD/oz
- `monthly_high_usd` / `monthly_low_usd` — highest and lowest daily fix that month
- `monthly_high_date` / `monthly_low_date` — exact dates of those extremes
- `mom_change_pct` — month-over-month change from prior month-end close
- `data_type` — `VERIFIED`
- `source_url` — direct URL to the source page
- `source_name` — publisher

## License

Data in the ESTIMATE files is derived from public historical knowledge and carries no warranty.  
Verified 2024–2025 data is sourced from LBMA fixings via Bullion Trading LLC — see their site for terms.

*Content was rephrased for compliance with licensing restrictions.*
