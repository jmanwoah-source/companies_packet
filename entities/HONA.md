---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 67.06
quant_composite_score: 83.53
market_cap: 51362326778.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.64
s5_sv_pct: 50.94
s5_dtc: 3.14
s5_pc_vol: 0.465
s5_em_5d_pct: 5.84
s5_div: 0.624
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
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
wiki_state_hash: 7d39cff55e891b14c7599a61f54d3ce0c3930e5ed189fb667f5cb69226a70365
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.06 / 83.53 |
| Market Cap | $51.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.890 / 0.200 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4277 / 0.4538 / 0.943 |
| Primary 0.45d Spread / OI / DTE | 34.97% / 66 / 32 |
| 25d Skew Norm / 5d Delta | 0.0414 / -0.1087 |
| 25d Call Wing (Spread / OI) | 66.67% / 362.0 |
| 25d Put Wing (Spread / OI) | 81.60% / 223.0 |
| Risk Note |  | convexity_gate: spread 35.0%; OI 66 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.64 | 50.94% | 3.14 | 0.4652 | 5.84% | 0.6238 | 0.0 |

### PRO Anomalies
- **[high] `volume_spike_anomaly`:** HONA shows unusual volume spike: 14.71M vs 3.68M average (4.0x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bullish (1.00) while the share price fell 4.5% on Dec 10
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,938 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
