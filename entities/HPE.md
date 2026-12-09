---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 31.73
quant_composite_score: 65.86
market_cap: 60825520000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 40.37
s5_sv_pct: 44.81
s5_dtc: 2.93
s5_pc_vol: 0.227
s5_em_5d_pct: 9.42
s5_div: -0.148
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 9421d32b1fd4e4b28ed2ff7a21bfefa7732f3792e5e89d7bc3b27723ed1dddfc
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.73 / 65.86 |
| Market Cap | $60.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.22 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.712 / 0.433 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6451 / 1.0970 / 0.588 |
| Primary 0.45d Spread / OI / DTE | 7.30% / 10089 / 37 |
| 25d Skew Norm / 5d Delta | 0.0877 / -0.0231 |
| 25d Call Wing (Spread / OI) | 8.49% / 6009.0 |
| 25d Put Wing (Spread / OI) | 15.07% / 430.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.38%), QTUM (1.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 40.37 | 44.81% | 2.93 | 0.2273 | 9.42% | -0.1479 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.39 was 36% above HPE's recorded price of $47.18 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HPE surged to 108% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** HPE price up 7.3% with significantly lower volume (0 vs 22.75M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
