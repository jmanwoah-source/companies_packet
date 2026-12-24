---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.87
quant_composite_score: 11.07
market_cap: 15872796862.0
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
s5_sv_pct: 62.14
s5_dtc: 2.85
s5_pc_vol: 1.192
s5_em_5d_pct: 10.45
s5_div: 0.247
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 00532fa1bab96e6bb54eca3f344bda8566eb8a6477d545271b00869fc97cf1a6
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.87 / 11.07 |
| Market Cap | $15.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 175.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.216 / 1.101 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8353 / 1.0104 / 0.827 |
| Primary 0.45d Spread / OI / DTE | 23.88% / 260 / 57 |
| 25d Skew Norm / 5d Delta | -0.0255 / -0.1972 |
| 25d Call Wing (Spread / OI) | 149.61% / 40.0 |
| 25d Put Wing (Spread / OI) | 103.83% / 36.0 |
| Risk Note |  | convexity_gate: spread 23.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.23 | 62.14% | 2.85 | 1.1917 | 10.45% | 0.2469 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 44% above SITM's recorded price of $161.54 (12 analysts)
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** SITM shows unusual volume drop: 583.58K vs 1.50M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
