---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 80.85
quant_composite_score: 90.43
market_cap: 52284889404.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 49.63
s5_dtc: 2.8
s5_pc_vol: 1.062
s5_em_5d_pct: 5.43
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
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
wiki_state_hash: 6c73ccf0e20971d6276a5250c567309933cd929b75b8a11f8eb05dee4a57ebfe
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.85 / 90.43 |
| Market Cap | $52.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.194 / 0.239 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3983 / 0.4870 / 0.818 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 166 / 39 |
| 25d Skew Norm / 5d Delta | 0.0339 / -0.0487 |
| 25d Call Wing (Spread / OI) | 56.72% / 307.0 |
| 25d Put Wing (Spread / OI) | 56.93% / 212.0 |
| Risk Note |  | convexity_gate: spread 28.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 49.63% | 2.8 | 1.0615 | 5.43% | -0.0032 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bearish (-1.00) while the share price rose 0.5% on Dec 6
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,940 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bullish (0.50) while the share price fell 2.3% on Dec 2
<!-- STAGE5_END -->
