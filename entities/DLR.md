---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -81.53
quant_composite_score: 9.23
market_cap: 64095971267.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.08
s5_sv_pct: 37.21
s5_dtc: 2.35
s5_pc_vol: 1.029
s5_em_5d_pct: 4.81
s5_div: -0.122
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: dcf5a6b858444cbfdd51146da6b8ce513c73765b76e448f96d04eb73462e59ad
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.53 / 9.23 |
| Market Cap | $64.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 169.42 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.135 / 1.106 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2864 / 0.3710 / 0.772 |
| Primary 0.45d Spread / OI / DTE | 17.02% / 274 / 38 |
| 25d Skew Norm / 5d Delta | 0.1704 / 0.0079 |
| 25d Call Wing (Spread / OI) | 34.67% / 594.0 |
| 25d Put Wing (Spread / OI) | 61.54% / 423.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (13.73%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.08 | 37.21% | 2.35 | 1.0287 | 4.81% | -0.1219 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $223.70 was 34% above DLR's recorded price of $166.40 (33 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DLR surged to 97% of volume, well above its 20-day avg of 15%
- **[medium] `options_skew_extreme`:** DLR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
