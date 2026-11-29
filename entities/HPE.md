---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 36.81
quant_composite_score: 68.4
market_cap: 56272160000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 33.1
s5_dtc: 2.93
s5_pc_vol: 0.553
s5_em_5d_pct: 10.03
s5_div: 0.075
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8defec7b96c2c032f144c7260e7b0eeb22cee2bb8234f0a8c7d23097fac6f0b4
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 36.81 / 68.40 |
| Market Cap | $56.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.76 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.799 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6078 / 0.9449 / 0.643 |
| Primary 0.45d Spread / OI / DTE | 12.12% / 2780 / 48 |
| 25d Skew Norm / 5d Delta | 0.1897 / N/A |
| 25d Call Wing (Spread / OI) | 12.88% / 3641.0 |
| 25d Put Wing (Spread / OI) | 11.44% / 782.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -5, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.13%), QTUM (1.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 33.1% | 2.93 | 0.5533 | 10.03% | 0.0749 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $65.82 sits 53% above current price $42.76 for HPE (21 analysts)
- **[medium] `options_skew_extreme`:** HPE 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** HPE price up 4.8% with lower than average volume (10.65M vs 19.23M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
