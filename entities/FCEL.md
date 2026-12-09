---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -85.49
quant_composite_score: 7.25
market_cap: 822728677.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.41
s5_sv_pct: 38.9
s5_dtc: 4.4
s5_pc_vol: 0.369
s5_em_5d_pct: 16.97
s5_div: 0.179
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 7254abbef1183804be0273695a6f8ed0500012a3e3557773b3c77f3c43cbcb98
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -85.49 / 7.25 |
| Market Cap | $822.7M (Sweet Spot $2B-$80B: No) |
| Price | 10.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.165 / 1.248 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1415 / 1.4455 / 0.790 |
| Primary 0.45d Spread / OI / DTE | 33.33% / 3284 / 37 |
| 25d Skew Norm / 5d Delta | -0.0140 / 0.0749 |
| 25d Call Wing (Spread / OI) | 142.86% / 601.0 |
| 25d Put Wing (Spread / OI) | 111.11% / 2012.0 |
| Risk Note |  | convexity_gate: spread 33.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 8, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.41 | 38.9% | 4.4 | 0.3689 | 16.97% | 0.1792 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 138% above FCEL's recorded price of $8.86 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FCEL surged to 71% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** FCEL price down 3.1% with lower than average volume (4.59M vs 6.48M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
