---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -73.9
quant_composite_score: 13.05
market_cap: 1716502340.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -46.08
s5_sv_pct: 34.78
s5_dtc: 3.83
s5_pc_vol: 0.15
s5_em_5d_pct: 11.27
s5_div: -0.094
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 76a89f53d512bdac70a8fece6d191e8341933c3887b63467cb1687276edde36c
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.90 / 13.05 |
| Market Cap | $1.72B (Sweet Spot $2B-$80B: No) |
| Price | 6.86 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.245 / 1.051 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8156 / 1.0223 / 0.798 |
| Primary 0.45d Spread / OI / DTE | 16.67% / 1376 / 36 |
| 25d Skew Norm / 5d Delta | 0.0289 / 0.2355 |
| 25d Call Wing (Spread / OI) | 18.18% / 7804.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 611.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -46.08 | 34.78% | 3.83 | 0.1499 | 11.27% | -0.0938 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 was 68% above RDW's recorded price of $6.89 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 98% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** RDW price up 3.0% with significantly lower volume (0 vs 11.24M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
