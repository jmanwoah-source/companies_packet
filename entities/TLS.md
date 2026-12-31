---
ticker: TLS
name: "Telos Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 18.08
quant_composite_score: 59.04
market_cap: 844526505.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 66.3
s5_dtc: 1.57
s5_pc_vol: 0.417
s5_em_5d_pct: 12.37
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 7432764c4cfcc7e850d19de9c9cc4e0f7b28d5501477bb1475bbbe7e6982e15a
---

# Telos Corporation (TLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.08 / 59.04 |
| Market Cap | $844.5M (Sweet Spot $2B-$80B: No) |
| Price | 11.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.458 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8190 / 0.5824 / 1.406 |
| Primary 0.45d Spread / OI / DTE | 35.71% / 192 / 50 |
| 25d Skew Norm / 5d Delta | -0.2650 / N/A |
| 25d Call Wing (Spread / OI) | 155.56% / 8.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 247.0 |
| Risk Note |  | convexity_gate: spread 35.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 66.3% | 1.57 | 0.4173 | 12.37% | None | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TLS surged to 29% of volume, well above its 20-day avg of 14%
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TLS surged to 26% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** TLS price up 3.7% with significantly lower volume (0 vs 1.57M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
