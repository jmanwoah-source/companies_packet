---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 60.64
quant_composite_score: 80.32
market_cap: 8261457444.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.79
s5_sv_pct: 49.11
s5_dtc: 2.65
s5_pc_vol: 0.05
s5_em_5d_pct: 7.36
s5_div: -0.055
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5d47e48a3c68a67392ded3f75ad54dd1d07cb468467846cf8eb93342c73bace5
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.64 / 80.32 |
| Market Cap | $8.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.16 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.774 / 0.176 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5289 / 0.4762 / 1.111 |
| Primary 0.45d Spread / OI / DTE | 17.02% / 589 / 50 |
| 25d Skew Norm / 5d Delta | 0.0851 / N/A |
| 25d Call Wing (Spread / OI) | 68.57% / 32.0 |
| 25d Put Wing (Spread / OI) | 91.36% / 53.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.79 | 49.11% | 2.65 | 0.0504 | 7.36% | -0.055 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MDB]]

### PRO Anomalies
- **[high] `short_interest_spike`:** Short interest in ESTC rose 50% to 6.77M shares (7.0% of float, ~2.7 days to cover)
- **[medium] `price_sentiment_divergence`:** ESTC price up 4.8% with significantly lower volume (0 vs 2.20M average, 0.0x), weak move that may not be sustainable
- **[medium] `trending_stock_bullish`:** ESTC is trending bullish with a 4.8% price move and positive sentiment shift
<!-- STAGE5_END -->
