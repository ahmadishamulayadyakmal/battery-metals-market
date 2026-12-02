# Global Battery Metals Market Monitor

Five metals that power lithium-ion batteries — nickel, lithium, cobalt,
natural graphite and manganese — in 2024: who mines them, who refines
them, how much is left in the ground, what happened to prices, and where
supply risk is concentrated.

**Short answer:** mining is concentrated in one country per metal (except
lithium), refining is concentrated in China (except nickel, where
Indonesia now leads), and the riskiest metal in the set is natural
graphite — China mines 79% of it and refines more than 90% of
battery-grade output. Prices tell the other half of the story: the
2021–2022 boom collapsed by 2024 for every metal with a price series
here, and lithium fell the furthest.

## Key findings

### 1. One country mines most of each metal — except lithium

| Metal | Top miner, 2024 | Share | World mine production |
|---|---|---|---|
| Cobalt | Congo (Kinshasa) | **75.9%** | 290,000 t |
| Natural graphite | China | **79.4%** | 1,600,000 t |
| Nickel | Indonesia | **59.5%** | 3,700,000 t |
| Manganese | South Africa | **37.0%** | 20,000,000 t |
| Lithium | Australia | **36.7%** | 240,000 t |

Source: USGS Mineral Commodity Summaries 2025. Lithium is the only metal
whose top miner holds less than 40%; its top three (Australia, Chile,
China) still supply 74.2% of world output.

### 2. Refining is the chokepoint — and it sits in China

| Metal | Top refiner, 2024 | Share |
|---|---|---|
| Natural graphite (battery-grade) | China | **>90%** |
| Cobalt | China | **~75%** |
| Lithium chemicals | China | **~70%** |
| Nickel | Indonesia | **~45%** (China ~35%) |

Source: IEA Global Critical Minerals Outlook 2025. Nickel is the
exception: Indonesia's share of refined nickel rose from 16% in 2017 to
~45% in 2024 after the 2020 ore export ban. The IEA reports the top-3
refining share across strategic minerals rose from 82% in 2020 to 86%
in 2024, and China is the leading refiner for 19 of 20 strategic
minerals at an average share of ~70%. Downstream, China produced 80%
of the world's battery cells in 2024 and holds ~85% of cell-manufacturing
capacity (IEA Global EV Outlook 2025); EV battery demand passed
950 GWh in 2024, up 25% on 2023, with ~60% of it in China.

### 3. The ground lasts longest where the risk is highest

Reserve life at the 2024 production rate (world reserves ÷ 2024 output,
a snapshot, not a forecast):

| Metal | World reserves | Reserve life |
|---|---|---|
| Natural graphite | 290,000,000 t | **181 years** |
| Lithium | 30,000,000 t | **125 years** |
| Manganese | 1,700,000,000 t | **85 years** |
| Cobalt | 11,000,000 t | **38 years** |
| Nickel | >130,000,000 t | **35 years** |

Source: USGS MCS 2025. The country holding the most reserves is often
not the country mining the most: Chile holds the largest lithium
reserves (9,300,000 t, 31.0% of world) while Australia mines the most;
South Africa holds the largest manganese reserves (560,000,000 t, 32.9%)
ahead of Australia (500,000,000 t, 29.4%); Indonesia holds the largest
nickel reserves (55,000,000 t, 42.3%); DR Congo holds the largest
cobalt reserves (6,000,000 t, 54.5%).

### 4. Prices: the 2022 boom collapsed by 2024

- **Nickel (LME):** annual average USD 25,815/t in 2022 → USD 17,000/t
  in 2024; monthly peak USD 33,924/t in March 2022, USD 15,436/t in
  October 2026 (IMF PCPS).
- **Lithium metal (IMF `PLITH`, 99% — see the warning below):** monthly
  peak USD 490,008/t in April 2022, then a maximum drawdown of −84.3%;
  2024 average USD 113,585/t; USD 132,771/t in October 2026.
- **Lithium carbonate (a different product — see below):** US annual
  average USD 71,100/t in 2022 → USD 14,000/t in 2024, a fall of 80%
  (Benchmark Mineral Intelligence via USGS).
- **Cobalt (LME):** USD 28.83/lb in 2022 → USD 12.00/lb in 2024, a fall
  of 58% (USGS).
- **Graphite flake (US import unit value):** USD 1,340/t in 2020 →
  USD 1,070/t in 2024 (USGS).
- **Manganese:** no open-access price series was found — a stated gap,
  not a zero.

### 5. Supply-risk index, 2024

Composite score (0–100) = 0.45 × mining HHI/100 + 0.35 × refining
HHI/100 + 0.20 × reserve HHI/100, where HHI is the Herfindahl-Hirschman
Index of country shares (US DOJ bands: <1,500 unconcentrated,
1,500–2,500 moderate, >2,500 highly concentrated). Refining HHI is a
lower bound — the IEA publishes top-country shares only. Manganese has
no published refining share, so its score is reweighted 0.70 mining +
0.30 reserves and flagged in `data/risk_index_2024.csv`.

| Metal | Mining HHI | Refining HHI (lower bound) | Reserve HHI | Risk score | Band |
|---|---|---|---|---|---|
| Natural graphite | 6,381 | 8,100 | 1,686 | **60.4** | **Critical** |
| Cobalt | 5,872 | 5,625 | 3,338 | **52.8** | **High** |
| Nickel | 3,772 | 3,250 | 2,430 | **33.2** | Moderate |
| Lithium | 2,215 | 4,900 | 1,927 | **31.0** | Moderate |
| Manganese | 2,200 | — | 2,491 | **22.9** | Low |

Graphite is the only Critical metal: China dominates mining, refining
and (jointly with Brazil) reserves. Cobalt is High on every stage at
once — DRC mines 75.9% and holds 54.5% of reserves, while China refines
~75%. Manganese scores Low despite South Africa mining 37%, because
its reserves are spread across Australia, South Africa, Brazil and China.

The score measures **concentration only**. It does not score political
stability, trade policy, or substitutability. The mitigations are real
but partial, and USGS documents them: cobalt-free LFP batteries took
significant market share in China; synthetic graphite competes with
natural graphite in batteries; low-nickel and nickel-free steels
substitute for nickel in some uses; lithium compounds can be substituted
in some battery, ceramic and grease applications.

## Lithium: read this before using the price series

This repo contains **two different lithium prices — do not mix them up**:

- **Lithium metal, 99%** — IMF PCPS indicator `PLITH`, Shanghai Metals
  Market assessment, monthly, Jan 2015–Oct 2026
  (`data/prices_monthly.csv`). Used for direction, volatility and
  co-movement only.
- **Lithium carbonate, battery-grade** — US annual average, 2020–2024
  (`data/annual_prices.csv`), price assessments by Benchmark Mineral
  Intelligence via USGS MCS 2025.

Lithium metal is a further refining step beyond the chemicals and trades
at a large multiple of their price: battery-grade lithium carbonate
spot in China was about CNY 85,300/t in early December 2026 (Trading
Economics), roughly USD 12,000/t — against USD 132,771/t for IMF lithium
metal in October 2026. Some secondary sites label the IMF series as
"lithium carbonate"; that is wrong. No monthly carbonate series with
open access exists (IMF, World Bank Pink Sheet and FRED carry none; the
China benchmark sits behind CEIC/SMM/Benchmark paywalls).

## How to run

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt

# Reproduce the data (IMF prices are downloaded live; USGS/IEA tables
# are transcribed in data/raw/ and validated by the build script)
.venv/bin/python -m src.download_data
.venv/bin/python -m src.build_data

# Notebook (executed, 16 cells, 0 errors)
.venv/bin/python notebooks/build_notebook.py
.venv/bin/python -m jupyter nbconvert --to notebook --execute \
    notebooks/01_market_monitor.ipynb --output 01_market_monitor.ipynb

# Dashboard
.venv/bin/streamlit run app/app.py
```

## Files

- `data/mine_production_2024.csv` — 2024 mine production by country (60 rows)
- `data/reserves_2024.csv` — 2024 reserves by country (63 rows)
- `data/prices_monthly.csv` — IMF monthly prices, Jan 2015–Oct 2026 (284 rows)
- `data/annual_prices.csv` — USGS annual benchmark prices, 2020–2024 (20 rows)
- `data/refining_shares_2024.csv` — IEA refining shares (9 rows)
- `data/risk_index_2024.csv` — HHI per stage + composite risk score
- `data/raw/` — the transcribed USGS/IEA tables, one source per row
- `data/SOURCES.md` — exact source, URL and access date per file
- `notebooks/01_market_monitor.ipynb` — executed EDA + risk index
- `app/app.py` — Streamlit dashboard

## Limitations

- Latest complete data year is 2024 (USGS MCS 2025); 2025 figures exist
  only as estimates in the MCS 2026 edition, which also revised some
  2024 values (notably manganese: Australia 2,800 kt → 1,600 kt,
  Ghana 820 kt → 1,280 kt). This repo uses the MCS 2025 vintage
  consistently for all five metals; the revision is disclosed in
  `data/SOURCES.md`.
- USGS world totals are rounded: listed countries sum to 98.2%
  (lithium, US output withheld), 99.4% (cobalt), 98.8% (nickel),
  101.9% (graphite), 99.3% (manganese) of the published total.
  "Other countries" is kept as one block in the HHI, which slightly
  overstates mining concentration.
- Monthly prices exist only for nickel and lithium metal. Cobalt,
  graphite and lithium carbonate have annual USGS benchmarks only;
  manganese has no price series at all.
- Refining HHI is a lower bound; the IEA publishes top-country shares,
  not a full breakdown. Manganese has no refining component.
- Mine production is measured whatever the end use: only part of nickel
  and manganese output goes to batteries — stainless and alloy steel
  account for more than 85% of US nickel consumption (USGS) — while
  batteries were 87% of lithium use in 2024 (USGS).
- Reserve life is a snapshot at the 2024 production rate; reserves are
  revised as deposits are proven and as prices and technology change.
