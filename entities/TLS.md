---
ticker: TLS
name: "Telos Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 19.6
quant_composite_score: 59.8
market_cap: 844526505.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 58.72
s5_dtc: 1.57
s5_pc_vol: 0.449
s5_em_5d_pct: 11.62
s5_div: 0.233
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ee84c777889a7170fe8ce0b1cc675043a4899f73139bf477b6017a537f0f8429
---

# Telos Corporation (TLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.60 / 59.80 |
| Market Cap | $844.5M (Sweet Spot $2B-$80B: No) |
| Price | 11.48 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.562 / 0.394 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 51 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 138.46% / 8.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CACI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 58.72% | 1.57 | 0.4488 | 11.62% | 0.2333 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TLS surged to 26% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** TLS price up 3.7% with significantly lower volume (0 vs 1.57M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentisense_score_3std_deviation`:** TLS SentiSense Score is significantly above, 3.5 standard deviations above baseline (current: 14.45, baseline: 5.67)
<!-- STAGE5_END -->
