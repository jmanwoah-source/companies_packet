---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -2.42
quant_composite_score: 48.79
market_cap: 25480800000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 15.63
s5_sv_pct: 44.15
s5_dtc: 1.67
s5_pc_vol: 0.744
s5_em_5d_pct: 12.65
s5_div: 0.364
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0adcd750e30472b3d98f8cb155f4b37d2048b44e263483ad069bcc92c91a2225
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.42 / 48.79 |
| Market Cap | $25.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.17 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.583 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0009 / 1.2091 / 0.828 |
| Primary 0.45d Spread / OI / DTE | 8.44% / 1275 / 58 |
| 25d Skew Norm / 5d Delta | 0.0351 / -0.0131 |
| 25d Call Wing (Spread / OI) | 9.52% / 1058.0 |
| 25d Put Wing (Spread / OI) | 6.45% / 1805.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.63 | 44.15% | 1.67 | 0.7437 | 12.65% | 0.3642 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRWV]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NBIS sentiment reads bullish (0.13) while the share price fell 6.4% on Dec 22
- **[medium] `analyst_target_divergence`:** Analyst mean target $218.27 was 134% above NBIS's recorded price of $93.03 (22 analysts)
- **[medium] `price_sentiment_divergence`:** NBIS price down 6.4% with lower than average volume (14.46M vs 22.19M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
