---
ticker: UCTT
name: "Ultra Clean Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 8.57
quant_composite_score: 54.29
market_cap: 1974519746.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.05
s5_sv_pct: 42.62
s5_dtc: 2.87
s5_pc_vol: 0.366
s5_em_5d_pct: 10.79
s5_div: 0.247
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: dc8df3da668e19d72e71a7783672aae4f6e1835fe76b86cfd0d5a8048c5274d6
---

# Ultra Clean Holdings, Inc. (UCTT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.57 / 54.29 |
| Market Cap | $1.97B (Sweet Spot $2B-$80B: No) |
| Price | 41.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.471 / 0.398 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9767 / 0.8692 / 1.124 |
| Primary 0.45d Spread / OI / DTE | 63.41% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0632 / N/A |
| 25d Call Wing (Spread / OI) | 72.73% / 28.0 |
| 25d Put Wing (Spread / OI) | 19.51% / 2.0 |
| Risk Note |  | convexity_gate: spread 63.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.05 | 42.62% | 2.87 | 0.3663 | 10.79% | 0.2473 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.43 was 164% above UCTT's recorded price of $36.81 (7 analysts)
- **[medium] `options_skew_extreme`:** UCTT 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** UCTT price down 5.3% with significantly lower volume (0 vs 1.08M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
