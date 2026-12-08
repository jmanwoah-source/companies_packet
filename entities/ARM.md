---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.41
quant_composite_score: 64.71
market_cap: 172687298870.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.73
s5_sv_pct: 51.7
s5_dtc: 2.58
s5_pc_vol: 1.293
s5_em_5d_pct: 11.62
s5_div: 0.081
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 9e4223d2237a998eea5c4a32f5297ea4bc020901caa2f8b7d3fbfadc80117f28
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.41 / 64.71 |
| Market Cap | $172.69B (Sweet Spot $2B-$80B: No) |
| Price | 161.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.542 / 0.285 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8186 / 1.1777 / 0.695 |
| Primary 0.45d Spread / OI / DTE | 5.11% / 2681 / 38 |
| 25d Skew Norm / 5d Delta | 0.0986 / 0.0118 |
| 25d Call Wing (Spread / OI) | 11.06% / 1194.0 |
| 25d Put Wing (Spread / OI) | 8.37% / 2037.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.91%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.73 | 51.7% | 2.58 | 1.2934 | 11.62% | 0.081 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.42 was 73% above ARM's recorded price of $153.85 (41 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 95% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** ARM price down 4.7% with lower than average volume (4.91M vs 6.19M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
