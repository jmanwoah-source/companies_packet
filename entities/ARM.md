---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 55.68
quant_composite_score: 77.84
market_cap: 182538680025.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.17
s5_sv_pct: 47.48
s5_dtc: 2.58
s5_pc_vol: 1.063
s5_em_5d_pct: 10.1
s5_div: 0.114
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: b3db5d8699afbd70cc47ab05efe49bda25a54294537e3e05549e8f86c8048da0
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 55.68 / 77.84 |
| Market Cap | $182.54B (Sweet Spot $2B-$80B: No) |
| Price | 171.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.851 / 0.317 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6962 / 1.2340 / 0.564 |
| Primary 0.45d Spread / OI / DTE | 21.79% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0868 / -0.0591 |
| 25d Call Wing (Spread / OI) | 44.16% / 0.0 |
| 25d Put Wing (Spread / OI) | 33.72% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (0.91%), QTUM (0.79%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.17 | 47.48% | 2.58 | 1.0628 | 10.1% | 0.1143 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.42 sat 53% above ARM's price of $173.82 when this signal was computed (41 analysts)
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bullish (0.43) while the share price fell 3.2% on Dec 2
- **[medium] `price_sentiment_divergence`:** ARM price down 3.2% with lower than average volume (4.23M vs 5.68M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
