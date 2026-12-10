---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 45.46
quant_composite_score: 72.73
market_cap: 52284889404.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 45.15
s5_sv_pct: 61.81
s5_dtc: 3.14
s5_pc_vol: 0.243
s5_em_5d_pct: 5.71
s5_div: 0.668
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 9e35b69ef7b2a1b984537d31fbd1b52fe24296e21dee2c877d5d53e5c12cb70b
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.46 / 72.73 |
| Market Cap | $52.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.659 / 0.242 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4222 / 0.4308 / 0.980 |
| Primary 0.45d Spread / OI / DTE | 38.71% / 228 / 36 |
| 25d Skew Norm / 5d Delta | 0.1234 / N/A |
| 25d Call Wing (Spread / OI) | 56.00% / 348.0 |
| 25d Put Wing (Spread / OI) | 43.24% / 215.0 |
| Risk Note |  | convexity_gate: spread 38.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 45.15 | 61.81% | 3.14 | 0.2432 | 5.71% | 0.6683 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HONA surged to 171% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bullish (0.80) while the share price fell 3.0% on Dec 9
- **[medium] `price_sentiment_divergence`:** HONA price up 3.9% with significantly lower volume (0 vs 2.91M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
