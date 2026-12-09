# build3-source-data (MOCK data)

Simulated **source system** for the Build 3 Fabric project. All data is synthetic.

## exports/ — ad-platform monthly deliveries (owner: paid media / vendor)
| File | Rows |
|---|---|
| google_ads_2026-08.csv | 248 |
| google_ads_2026-09.csv | 248 |
| google_ads_2026-10.csv | 260 |
| meta_2026-08.csv | 93 |
| meta_2026-09.csv | 92 |
| meta_2026-10.csv | 96 |
| **Total** | **1,037** |

Schema: `Date, Channel, Market, Campaign, Impressions, Clicks, Cost, Conversions, Revenue, Currency`

Known source issues (by design): mixed date formats (ISO, dd/mm/yyyy, "Aug 01, 2026"),
cost as text with $ / £, channel/market/campaign spelling variants, GBP rows,
missing revenue ("", "-", "N/A") and conversions, re-sent rows across deliveries, one revenue outlier.

## reference/ — business-owned lookup data
- `ref_channel_market_map.csv` — raw spelling → clean value (owner: marketing ops)
- `ref_campaign_master.csv` — valid campaigns with channel, market, type (owner: marketing ops)
- `ref_fx_rates.csv` — monthly rate to USD (owner: finance)

## Reconciliation targets (after cleaning)
1,012 rows · ROAS 3.6206 · cost coverage 97.5%
