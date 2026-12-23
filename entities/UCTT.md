---
ticker: UCTT
name: "Ultra Clean Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 25.48
quant_composite_score: 62.74
market_cap: 1974519746.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 35.72
s5_sv_pct: 55.05
s5_dtc: 2.87
s5_pc_vol: 0.525
s5_em_5d_pct: 11.0
s5_div: 0.199
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4937e38497fc3c9a929e24c93c422422abb2175476475b9f45c7ed01717d58fb
---

# Ultra Clean Holdings, Inc. (UCTT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 25.48 / 62.74 |
| Market Cap | $1.97B (Sweet Spot $2B-$80B: No) |
| Price | 41.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.663 / 0.442 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7275 / 0.9895 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 77.42% / 0 / 58 |
| 25d Skew Norm / 5d Delta | -0.0012 / N/A |
| 25d Call Wing (Spread / OI) | 147.83% / 5.0 |
| 25d Put Wing (Spread / OI) | 159.32% / 2.0 |
| Risk Note |  | convexity_gate: spread 77.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 35.72 | 55.05% | 2.87 | 0.5255 | 11.0% | 0.1994 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.43 was 162% above UCTT's recorded price of $37.07 (7 analysts)
- **[medium] `price_sentiment_divergence`:** UCTT price down 5.3% with significantly lower volume (0 vs 1.08M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** UCTT sentiment reads bullish (1.00) while the share price fell 4.9% on Dec 21
<!-- STAGE5_END -->
