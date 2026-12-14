---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 2.82
quant_composite_score: 51.41
market_cap: 3967600000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 50.18
s5_dtc: 2.21
s5_pc_vol: 0.118
s5_em_5d_pct: 14.02
s5_div: -0.343
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 899dab59a1c6627b861f93616f30ad632b472328a987e879a8cdeb0651900afb
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.82 / 51.41 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.533 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0172 / 1.3553 / 0.750 |
| Primary 0.45d Spread / OI / DTE | 15.79% / 17 / 32 |
| 25d Skew Norm / 5d Delta | 0.0308 / -0.0913 |
| 25d Call Wing (Spread / OI) | 30.51% / 802.0 |
| 25d Put Wing (Spread / OI) | 37.21% / 50.0 |
| Risk Note |  | convexity_gate: OI 17 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 50.18% | 2.21 | 0.1178 | 14.02% | -0.3432 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** MXL 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 108% above MXL's recorded price of $43.60 (11 analysts)
- **[medium] `options_skew_extreme`:** MXL 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
