---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -13.98
quant_composite_score: 43.01
market_cap: 3967600000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.46
s5_sv_pct: 48.52
s5_dtc: 2.21
s5_pc_vol: 1.272
s5_em_5d_pct: 14.57
s5_div: -0.077
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 89c427bbd693147a642902c7d704857f2534d0fd20600edda38023d33ac1d1d9
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.98 / 43.01 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.561 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9834 / 1.3462 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 5.41% / 72 / 35 |
| 25d Skew Norm / 5d Delta | 0.2077 / N/A |
| 25d Call Wing (Spread / OI) | 73.68% / 785.0 |
| 25d Put Wing (Spread / OI) | 29.70% / 128.0 |
| Risk Note |  | convexity_gate: OI 72 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.46 | 48.52% | 2.21 | 1.2721 | 14.57% | -0.0773 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 114% above MXL's recorded price of $42.42 (11 analysts)
- **[medium] `sentiment_price_divergence`:** MXL sentiment reads bullish (0.55) while the share price fell 5.5% on Dec 10
- **[medium] `options_skew_extreme`:** MXL 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
