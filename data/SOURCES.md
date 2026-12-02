# Data sources

Every number in `data/` traces to one of the sources below. Access date
for all sources: **2 December 2026**. Data year is **2024** unless stated
otherwise. Nothing in this repository was invented or hand-edited after
transcription: `src/build_data.py` validates the transcriptions
(recomputed shares, sum checks against published world totals) and
`src/download_data.py` downloads the monthly prices directly from the
IMF API.

## 1. USGS Mineral Commodity Summaries 2025 (January 2025) — mining and reserves

Publisher: U.S. Geological Survey.
Used for: all mine-production and reserve tonnages in
`data/raw/mine_production_2024_raw.csv` and
`data/raw/reserves_2024_raw.csv`, and the annual benchmark prices in
`data/raw/annual_prices_raw.csv`.

- Overview: https://www.usgs.gov/centers/national-minerals-information-center/mineral-commodity-summaries
- Lithium chapter: https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-lithium.pdf
- Cobalt chapter: https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-cobalt.pdf
- Nickel chapter: https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-nickel.pdf
- Graphite (Natural) chapter: https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-graphite.pdf
- Manganese chapter: https://pubs.usgs.gov/periodicals/mcs2025/mcs2025-manganese.pdf

Notes:
- Figures are USGS estimates for 2024 ("2024e"). USGS revises the
  previous year's figures in each new edition. Notably, the MCS 2026
  edition revised 2024 manganese production (Australia 2,800 kt → 1,600 kt;
  Ghana 820 kt → 1,280 kt) and world manganese reserves (1,700,000 kt →
  1,800,000 kt); this repo uses the MCS 2025 vintage consistently for
  all five metals so the tables are comparable, and the revision is
  disclosed here rather than silently mixed in.
- USGS world totals are rounded, so listed countries do not sum to
  exactly 100%: production sums to 98.2% (lithium, US output withheld),
  99.4% (cobalt), 98.8% (nickel), 101.9% (graphite), 99.3% (manganese).
  Shares are computed against the published world total and the gap is
  reported by `src/build_data.py`, not hidden.
- Reserves are the USGS definition: the part of identified resources
  that could be economically extracted at the time of determination.
  Some reserve figures are lower bounds ("more than 9,100,000 t" for
  nickel "Other countries"; world nickel total "more than 130,000,000 t")
  and some countries report NA (cobalt: New Caledonia; manganese:
  Côte d'Ivoire, Malaysia; graphite: Austria, Germany, Ukraine, United
  States — included in the world total with no separate figure).
- For Australia, the USGS table value is used (lithium 7,000,000 t;
  nickel 24,000,000 t; cobalt 1,700,000 t; manganese 500,000,000 t);
  the JORC-compliant subset is noted in the raw file (lithium 4,800,000 t;
  nickel 8,600,000 t; cobalt 610,000 t; manganese 110,000,000 t).
- Reserve life (world reserves ÷ 2024 production) is a snapshot, not a
  forecast: reserves are revised as deposits are proven and as prices
  and technology change. Lithium 125 years, nickel 35 years, cobalt
  38 years, graphite 181 years, manganese 85 years.

## 2. IMF Primary Commodity Price System (PCPS) — monthly prices

Source: International Monetary Fund, dataflow `IMF.RES:PCPS`
(version 9.0.0, dataset updated 2026-11-10), SDMX 2.1 API at
`https://api.imf.org/external/sdmx/2.1`. Key order:
`COUNTRY.INDICATOR.DATA_TRANSFORMATION.FREQUENCY`. Downloaded
2026-12-02 with `src/download_data.py`.

| File rows | IMF indicator | What it is | Unit |
|---|---|---|---|
| Nickel, Jan 2015–Oct 2026 | `PNICK` | Nickel, LME-based benchmark | USD per metric tonne |
| Lithium metal, Jan 2015–Oct 2026 | `PLITH` | Lithium **metal**, 99% battery grade, Shanghai Metals Market assessment | USD per metric tonne |

### Lithium: read this before using the series

`PLITH` is **lithium metal, 99%**, not lithium carbonate. Some
secondary sites label the same IMF series as "lithium carbonate"; that
is wrong — see CellsDesk ("The lithium series is the IMF's lithium, 99%
price from Shanghai Metals Market. It is not the same product as lithium
carbonate") and CommodityOrigins ("The series is lithium metal, not the
carbonate or hydroxide that battery makers buy").

Lithium metal is a further refining step beyond the chemicals and trades
at a large multiple of their price. For scale, battery-grade lithium
carbonate spot in China was about CNY 85,300/t in early December 2026
(Trading Economics, https://tradingeconomics.com/commodity/lithium),
roughly USD 12,000/t — against USD 132,771/t for IMF lithium metal in
October 2026. The carbonate price in this repo comes from a different,
clearly labelled source instead: the USGS annual average (Benchmark
Mineral Intelligence assessments, see below). A monthly carbonate
series with open access could not be found: the China carbonate
benchmark is published by CEIC/SMM/Benchmark Mineral Intelligence
behind paywalls, and the IMF, World Bank Pink Sheet and FRED carry no
lithium carbonate series. The metal series is therefore used here for
**direction, volatility and co-movement only** — never as a carbonate
contract reference.

### No monthly series for cobalt, graphite, manganese

Verified 2 December 2026: the IMF PCPS carries no monthly series for
cobalt (`PCOBALT` returns no data), manganese (`PMANG`, `PMANGORE`)
or graphite (`PGRAPHITE`), and FRED carries no cobalt mirror series.
Annual benchmark prices for cobalt, lithium carbonate and graphite
come from USGS MCS 2025 (below); no open-access manganese price series
was found, so manganese has no price row at all — a stated gap, not a
zero.

## 3. USGS MCS 2025 annual benchmark prices

From the "Salient Statistics — United States" table of each chapter
(see `data/raw/annual_prices_raw.csv` for the exact rows):

- Nickel: LME cash annual average, USD/t — 13,772 (2020), 18,476
  (2021), 25,815 (2022), 21,495 (2023), 17,000 (2024e).
- Cobalt: LME cash annual average, USD/lb — 14.21 (2020), 23.17
  (2021), 28.83 (2022), 15.48 (2023), 12.00 (2024e). Converted to
  USD/t in `data/annual_prices.csv` (× 2,204.6226).
- Lithium carbonate: battery-grade lithium carbonate annual average
  (US, real), USD/t — 10,100 (2020), 14,200 (2021), 71,100 (2022),
  41,300 (2023), 14,000 (2024e). Price assessments by Benchmark
  Mineral Intelligence Ltd. **This is carbonate, not metal.**
- Graphite: flake graphite average unit value of US imports, USD/t —
  1,340 (2020), 1,330 (2021), 1,200 (2022), 1,080 (2023), 1,070 (2024e).
- Manganese: no price series published in MCS 2025.

## 4. IEA Global Critical Minerals Outlook 2025 (May 2025) — refining

Publisher: International Energy Agency.
Used for: refining shares in `data/raw/refining_shares_2024_raw.csv`
and the concentration trend (top-3 refining share 82% in 2020 → 86%
in 2024; China the leading refiner for 19 of 20 strategic minerals at
an average share of ~70%).

- Report: https://www.iea.org/reports/global-critical-minerals-outlook-2025
- PDF: https://iea.blob.core.windows.net/assets/ef5e9b70-3374-4caa-ba9d-19c72253bfc4/GlobalCriticalMineralsOutlook2025.pdf

Notes:
- The IEA publishes top-country refining shares, not a full
  country-by-country breakdown. Refining HHI is therefore reported as
  a lower bound in `data/risk_index_2024.csv` (top-1 share squared,
  rest of world treated as fully fragmented).
- No manganese refining share is published in the IEA summary used
  here, so manganese has no refining component in the risk score
  (reweighted, flagged in the file).

## 5. IEA Global EV Outlook 2025 — demand context

- Report: https://www.iea.org/reports/global-ev-outlook-2025
- Used for: EV battery demand passed 950 GWh in 2024 (+25% vs 2023),
  ~60% of it in China; China produced 80% of the world's battery cells
  in 2024 and holds ~85% of cell-manufacturing capacity (>3 TWh).
- Lithium end use: batteries were 87% of global lithium use in 2024
  (USGS MCS 2025, Lithium chapter).
