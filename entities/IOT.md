---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 53.11
quant_composite_score: 76.56
market_cap: 23494481507.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.8
s5_sv_pct: 56.2
s5_dtc: 9.09
s5_pc_vol: 0.663
s5_em_5d_pct: 10.45
s5_div: 0.253
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_earnings
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 9e6d9c249f14ccf08fe7bf286009617c89758f32db5bc25e2945ddef9bbbb460
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 53.11 / 76.56 |
| Market Cap | $23.49B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.12 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.608 / 0.105 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6207 / 0.4121 / 1.506 |
| Primary 0.45d Spread / OI / DTE | 126.67% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.1237 / -0.2622 |
| 25d Call Wing (Spread / OI) | 193.65% / 0.0 |
| 25d Put Wing (Spread / OI) | 190.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 126.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: 0, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: ROBO (1.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.8 | 56.2% | 9.09 | 0.6634 | 10.45% | 0.2531 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $51.98 sat 26% above IOT's price of $41.25 when this signal was computed (24 analysts)
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 14,349 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `analyst_rating_acceleration`:** 3 analyst rating actions on IOT in the last 7 days (reiterating only)
<!-- STAGE5_END -->
