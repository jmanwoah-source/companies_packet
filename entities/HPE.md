---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 35.53
quant_composite_score: 67.76
market_cap: 60825520000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.09
s5_sv_pct: 33.08
s5_dtc: 2.93
s5_pc_vol: 0.487
s5_em_5d_pct: 9.42
s5_div: -0.055
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: fe8111ab272b346a3ac184fb431c4eead026b85f43d59f6e3519dc159cf3968a
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.53 / 67.76 |
| Market Cap | $60.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.22 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.763 / 0.448 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6316 / 1.0847 / 0.582 |
| Primary 0.45d Spread / OI / DTE | 4.75% / 3756 / 38 |
| 25d Skew Norm / 5d Delta | 0.0655 / -0.0933 |
| 25d Call Wing (Spread / OI) | 7.25% / 5877.0 |
| 25d Put Wing (Spread / OI) | 17.14% / 1052.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -15, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.38%), QTUM (1.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.09 | 33.08% | 2.93 | 0.4874 | 9.42% | -0.0552 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.39 was 46% above HPE's recorded price of $43.97 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HPE surged to 88% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** HPE price down 4.9% with significantly lower volume (0 vs 22.62M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
