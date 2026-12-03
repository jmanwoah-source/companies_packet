---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 15.51
quant_composite_score: 57.75
market_cap: 3673544508.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 33.99
s5_sv_pct: 39.44
s5_dtc: 3.3
s5_pc_vol: 0.714
s5_em_5d_pct: 10.45
s5_div: 0.225
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 54f01038a45440f21bbbd23b88e729cd1d9eeb9af23cdfe66bf1e3ca59f733d9
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.51 / 57.75 |
| Market Cap | $3.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 79.77 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.546 / 0.413 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 33.99 | 39.44% | 3.3 | 0.7143 | 10.45% | 0.225 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $121.40 sat 44% above DIOD's price of $84.15 when this signal was computed (5 analysts)
- **[medium] `sentiment_price_divergence`:** DIOD sentiment reads bullish (0.71) while the share price fell 6.9% on Dec 2
- **[medium] `mention_anomaly`:** DIOD experiencing significant mention volume spike: 17 mentions (2.2σ above its recent baseline)
<!-- STAGE5_END -->
