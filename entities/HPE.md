---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 42.17
quant_composite_score: 71.08
market_cap: 56272160000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 54.09
s5_sv_pct: 42.49
s5_dtc: 2.93
s5_pc_vol: 0.429
s5_em_5d_pct: 8.32
s5_div: 0.252
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6fd30d7f937a3c15d51d555946ed16a3cbfa232d08736a0bf6c36c01bd876a1d
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 42.17 / 71.08 |
| Market Cap | $56.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.853 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5799 / 1.1655 / 0.498 |
| Primary 0.45d Spread / OI / DTE | 131.08% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1588 / -0.0309 |
| 25d Call Wing (Spread / OI) | 100.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 188.06% / 0.0 |
| Risk Note |  | convexity_gate: spread 131.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -10, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.13%), QTUM (1.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 54.09 | 42.49% | 2.93 | 0.4291 | 8.32% | 0.2524 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Nov 23 print (after close), 4 of 22 covering firms moved in the five sessions that followed: 3 lowered their target (Piper Sandler's James Fish to $54, Susquehanna's Mehdi Hosseini to $55, one other), 1 published a price target (TD Cowen to $60). 18 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.77 sat 40% above HPE's price of $46.13 when this signal was computed (21 analysts)
- **[medium] `sentiment_price_divergence`:** HPE sentiment reads bullish (0.78) while the share price fell 1.2% on Dec 2
<!-- STAGE5_END -->
