---
ticker: AMBA
name: "Ambarella, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 3.29
quant_composite_score: 51.65
market_cap: 1555527818.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 42.16
s5_dtc: 4.38
s5_pc_vol: 0.604
s5_em_5d_pct: 13.47
s5_div: -0.09
s5_wc_mat: 0.013
s5_updated: "2026-11-29"
tags:
- pillar/physical_ai_robotics
- etf/robo
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 73294810f67dca63a3853fb807d79f588fc2506e105052c3b6ca7519f85c6716
---

# Ambarella, Inc. (AMBA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 3.29 / 51.65 |
| Market Cap | $1.56B (Sweet Spot $2B-$80B: No) |
| Price | 35.24 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.502 / 0.474 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8389 / 0.7861 / 1.067 |
| Primary 0.45d Spread / OI / DTE | 16.51% / 27 / 48 |
| 25d Skew Norm / 5d Delta | 0.1522 / N/A |
| 25d Call Wing (Spread / OI) | 6.06% / 132.0 |
| 25d Put Wing (Spread / OI) | 41.67% / 35.0 |
| Risk Note |  | convexity_gate: OI 27 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -4, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.70%), ROBO (1.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NXPI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 42.16% | 4.38 | 0.6042 | 13.47% | -0.0896 | 0.013 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** AMBA 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.36 sits 54% above current price $35.24 for AMBA (11 analysts)
- **[high] `analyst_reaction`:** After the Nov 24 print (after close), 3 of 12 covering firms have moved so far: 1 downgraded (B of A Securities, Neutral to Underperform), 1 lowered its target (Rosenblatt's Kevin Cassidy to $55), 1 published a price target (Morgan Stanley's Joseph Moore to $42). 9 firms have not published since.
<!-- STAGE5_END -->
