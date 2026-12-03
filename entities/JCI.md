---
ticker: JCI
name: "Johnson Controls International plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -43.02
quant_composite_score: 28.49
market_cap: 82323432000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.74
s5_sv_pct: 25.66
s5_dtc: 1.45
s5_pc_vol: 2.441
s5_em_5d_pct: 5.02
s5_div: -0.047
s5_wc_mat: 0.713
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 557be20d28066e4eb1c82b53ed5e6cb211490f4831b1559420beebdf71fd3f33
---

# Johnson Controls International plc (JCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.02 / 28.49 |
| Market Cap | $82.32B (Sweet Spot $2B-$80B: No) |
| Price | 137.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.414 / 0.805 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3407 / 0.5151 / 0.661 |
| Primary 0.45d Spread / OI / DTE | 53.57% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0839 / -0.0897 |
| 25d Call Wing (Spread / OI) | 61.05% / 0.0 |
| 25d Put Wing (Spread / OI) | 118.70% / 0.0 |
| Risk Note |  | convexity_gate: spread 53.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (9.09%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 25% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | No structural kill vector identified; negative share count growth (-3.46%) and positive gross margin expansion (62 bps QoQ) indicate fortress characteristics rather than dilution or margin erosion. |
| Tribunal Summary | The corpus provides no evidence of customer concentration, WIP inventory stalls, or dilution spirals. The engine signals confirm negative share count growth and improving gross margins, which de-risk the thesis against typical structural failure modes. While the Altman Z-score (3.765) is below the 4.5 waiver threshold, the absence of negative FCF or backlog deterioration in the provided slice prevents a fortress erosion argument. The long thesis survives on reported facts of margin expansion and share count contraction. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.74 | 25.66% | 1.45 | 2.4412 | 5.02% | -0.0466 | 0.713 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** JCI 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_spike_anomaly`:** JCI shows unusual volume spike: 10.42M vs 5.04M average (2.1x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $174.90 sits 25% above current price $139.77 for JCI (21 analysts)

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.713)
- [MODIFIED] Our future success depends on our ability to develop or acquire, manufacture and bring competitive, and increasingly complex, products and services to market quickly and cost-effectively. Our ability 
- [MODIFIED] Supply chain disruptions, component shortages and supplier concentration could adversely affect our business, financial condition and results of operations. We use a wide range of materials (primarily
<!-- STAGE5_END -->
