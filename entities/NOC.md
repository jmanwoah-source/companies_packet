---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 24.31
quant_composite_score: 62.16
market_cap: 83363155200.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.51
s5_sv_pct: 35.18
s5_dtc: 2.42
s5_pc_vol: 2.254
s5_em_5d_pct: 3.78
s5_div: -0.008
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b6602a1e3abdfca3c10e09a76ef8aaed09f05890e4397db25069b701e8ea69c5
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.31 / 62.16 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 586.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.459 / 0.248 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2897 / 0.2444 / 1.185 |
| Primary 0.45d Spread / OI / DTE | 35.93% / 12 / 38 |
| 25d Skew Norm / 5d Delta | -0.0003 / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 73.0 |
| 25d Put Wing (Spread / OI) | 79.29% / 1.0 |
| Risk Note |  | convexity_gate: spread 35.9%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.75%), QTUM (1.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.51 | 35.18% | 2.42 | 2.254 | 3.78% | -0.0076 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GD]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 130% of volume, well above its 20-day avg of 14%
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bearish (-0.50) while the share price rose 0.5% on Dec 6
- **[medium] `options_pc_ratio_extreme`:** NOC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
