---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -65.85
quant_composite_score: 17.07
market_cap: 217135941465.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.64
s5_sv_pct: 31.39
s5_dtc: 2.74
s5_pc_vol: 0.293
s5_em_5d_pct: 5.84
s5_div: 0.156
s5_wc_mat: null
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 10041ef600fbdb6be41384c4d565290021a68937a41dd85bc4a89b7434e6cf0a
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.85 / 17.07 |
| Market Cap | $217.14B (Sweet Spot $2B-$80B: No) |
| Price | 87.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.198 / 0.869 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4210 / 0.3773 / 1.116 |
| Primary 0.45d Spread / OI / DTE | 24.52% / 2 / 43 |
| 25d Skew Norm / 5d Delta | 0.0271 / 0.0078 |
| 25d Call Wing (Spread / OI) | 26.14% / 15.0 |
| 25d Put Wing (Spread / OI) | 22.56% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.5%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.64 | 31.39% | 2.74 | 0.2929 | 5.84% | 0.1558 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $155.01 was 86% above BABA's recorded price of $82.92 (40 analysts)
- **[medium] `price_sentiment_divergence`:** BABA price down 2.9% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** BABA 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
