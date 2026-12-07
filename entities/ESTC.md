---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 83.2
quant_composite_score: 91.6
market_cap: 8462286118.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 56.64
s5_dtc: 2.63
s5_pc_vol: 0.028
s5_em_5d_pct: 7.91
s5_div: -0.152
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 19db4904e807576d20ba17c23ef11d80cb54bb7771e62080c0d7236e9ae97786
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.20 / 91.60 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 80.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.228 / 0.213 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5251 / 0.5935 / 0.885 |
| Primary 0.45d Spread / OI / DTE | 43.48% / 117 / 39 |
| 25d Skew Norm / 5d Delta | -0.1339 / -0.1361 |
| 25d Call Wing (Spread / OI) | 77.23% / 469.0 |
| 25d Put Wing (Spread / OI) | 89.66% / 333.0 |
| Risk Note |  | convexity_gate: spread 43.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.75%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 56.64% | 2.63 | 0.0277 | 7.91% | -0.1519 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNOW]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 was 27% above ESTC's recorded price of $80.06 (26 analysts)
- **[medium] `trending_stock_bearish`:** ESTC is trending bearish with a -3.3% price move and negative sentiment shift
- **[medium] `price_sentiment_divergence`:** ESTC price down 3.3% with lower than average volume (1.69M vs 2.58M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
