---
ticker: JCI
name: "Johnson Controls International plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -31.04
quant_composite_score: 34.48
market_cap: 85450474000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -40.87
s5_sv_pct: 47.95
s5_dtc: 2.0
s5_pc_vol: 0.859
s5_em_5d_pct: 4.74
s5_div: -0.455
s5_wc_mat: 0.713
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 575a34b9969ebde2288dbd3cfab9c952ff783f11d21a07688025e2c40e4c783e
---

# Johnson Controls International plc (JCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.04 / 34.48 |
| Market Cap | $85.45B (Sweet Spot $2B-$80B: No) |
| Price | 142.37 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.354 / 0.627 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3544 / 0.3474 / 1.020 |
| Primary 0.45d Spread / OI / DTE | 11.20% / 5 / 52 |
| 25d Skew Norm / 5d Delta | 0.1067 / -0.0128 |
| 25d Call Wing (Spread / OI) | 29.63% / 1.0 |
| 25d Put Wing (Spread / OI) | 20.00% / 11.0 |
| Risk Note |  | convexity_gate: OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.89%)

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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -40.87 | 47.95% | 2.0 | 0.8594 | 4.74% | -0.455 | 0.713 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on JCI surged to 43% of volume, well above its 20-day avg of 11%
- **[medium] `volume_drop_anomaly`:** JCI shows unusual volume drop: 1.49M vs 3.96M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `short_interest_spike`:** Short interest in JCI rose 25% to 10.66M shares (1.8% of float, ~2.5 days to cover)

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.713)
- [MODIFIED] Our future success depends on our ability to develop or acquire, manufacture and bring competitive, and increasingly complex, products and services to market quickly and cost-effectively. Our ability 
- [MODIFIED] Supply chain disruptions, component shortages and supplier concentration could adversely affect our business, financial condition and results of operations. We use a wide range of materials (primarily
<!-- STAGE5_END -->
