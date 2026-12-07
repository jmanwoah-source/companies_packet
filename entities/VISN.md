---
ticker: VISN
name: "Vistance Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -54.03
quant_composite_score: 22.98
market_cap: 857090922.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.39
s5_sv_pct: 53.73
s5_dtc: 4.36
s5_pc_vol: 2.36
s5_em_5d_pct: 8.11
s5_div: 0.7
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 8d77f279e9f69ccbd032af02747f8d31d9b9d59d30bb645d50f1dbcd79c1f9a8
---

# Vistance Networks, Inc. (VISN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.03 / 22.98 |
| Market Cap | $857.1M (Sweet Spot $2B-$80B: No) |
| Price | 4.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.310 / 0.824 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.0745 / 0.6061 / 0.123 |
| Primary 0.45d Spread / OI / DTE | 52.31% / 0 / 39 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 9.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 52.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.39 | 53.73% | 4.36 | 2.36 | 8.11% | 0.7 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $5.67 was 34% above VISN's recorded price of $4.21 (3 analysts)
- **[medium] `price_sentiment_divergence`:** VISN price up 2.4% with lower than average volume (5.20M vs 7.33M average, 0.7x), weak move that may not be sustainable
- **[high] `options_iv_rank_spike`:** VISN implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 108%): the options market is pricing unusually large moves versus this stock's own history.
<!-- STAGE5_END -->
