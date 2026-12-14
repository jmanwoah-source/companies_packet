---
ticker: LASR
name: "nLIGHT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.72
quant_composite_score: 84.86
market_cap: 2294423540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.23
s5_sv_pct: 50.86
s5_dtc: 2.65
s5_pc_vol: 0.417
s5_em_5d_pct: 9.35
s5_div: 0.201
s5_wc_mat: 0.056
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 43fadb41b0d4d0e8412d6b7be1d410a2d02ba7b9dea011c8cc23be60ad99a613
---

# nLIGHT, Inc. (LASR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.72 / 84.86 |
| Market Cap | $2.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.796 / 0.064 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6718 / 1.0786 / 0.623 |
| Primary 0.45d Spread / OI / DTE | 45.83% / 44 / 32 |
| 25d Skew Norm / 5d Delta | -0.0113 / -0.2671 |
| 25d Call Wing (Spread / OI) | 41.86% / 95.0 |
| 25d Put Wing (Spread / OI) | 62.30% / 119.0 |
| Risk Note |  | convexity_gate: spread 45.8%; OI 44 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.23 | 50.86% | 2.65 | 0.4172 | 9.35% | 0.2012 | 0.056 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $57.00 was 44% above LASR's recorded price of $39.40 (8 analysts)
- **[medium] `options_pc_ratio_extreme`:** LASR put/call volume ratio reached the 98th percentile of its 1-year range (4.45): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LASR price down 4.3% with lower than average volume (530.05K vs 698.29K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
