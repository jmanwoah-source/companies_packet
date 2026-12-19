---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -14.34
quant_composite_score: 42.83
market_cap: 208173674023.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.42
s5_sv_pct: 24.28
s5_dtc: 2.74
s5_pc_vol: 3.038
s5_em_5d_pct: 5.64
s5_div: 0.139
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a801b4e864a0624775ec209e07b73b7bd4ecee6bd7d217753c68e60aa2dbacc9
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.34 / 42.83 |
| Market Cap | $208.17B (Sweet Spot $2B-$80B: No) |
| Price | 83.62 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.429 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4049 / 0.3674 / 1.102 |
| Primary 0.45d Spread / OI / DTE | 16.44% / 2 / 42 |
| 25d Skew Norm / 5d Delta | -0.0980 / N/A |
| 25d Call Wing (Spread / OI) | 73.68% / 1.0 |
| 25d Put Wing (Spread / OI) | 58.61% / 15.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.97%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.42 | 24.28% | 2.74 | 3.0375 | 5.64% | 0.1387 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $155.28 was 85% above BABA's recorded price of $83.58 (40 analysts)
- **[medium] `options_pc_ratio_extreme`:** BABA put/call volume ratio reached the 98th percentile of its 1-year range (3.04): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** BABA price down 2.9% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
