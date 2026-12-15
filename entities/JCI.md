---
ticker: JCI
name: "Johnson Controls International plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -62.65
quant_composite_score: 18.68
market_cap: 80540838000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.68
s5_sv_pct: 42.68
s5_dtc: 2.45
s5_pc_vol: 0.209
s5_em_5d_pct: 4.88
s5_div: -0.026
s5_wc_mat: 0.713
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6c78a3beffa697c36daad64dd920a32521bd9840e956a02cd59ea2208ec9a54c
---

# Johnson Controls International plc (JCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.65 / 18.68 |
| Market Cap | $80.54B (Sweet Spot $2B-$80B: No) |
| Price | 134.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.276 / 0.901 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3613 / 0.4149 / 0.871 |
| Primary 0.45d Spread / OI / DTE | 29.21% / 263 / 31 |
| 25d Skew Norm / 5d Delta | 0.0803 / 0.0191 |
| 25d Call Wing (Spread / OI) | 50.00% / 733.0 |
| 25d Put Wing (Spread / OI) | 29.13% / 479.0 |
| Risk Note |  | convexity_gate: spread 29.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (8.72%)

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.68 | 42.68% | 2.45 | 0.2087 | 4.88% | -0.0264 | 0.713 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $171.57 was 28% above JCI's recorded price of $133.87 (21 analysts)
- **[medium] `short_interest_spike`:** Short interest in JCI rose 25% to 10.66M shares (1.8% of float, ~2.5 days to cover)
- **[medium] `options_skew_extreme`:** JCI 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.713)
- [MODIFIED] Our future success depends on our ability to develop or acquire, manufacture and bring competitive, and increasingly complex, products and services to market quickly and cost-effectively. Our ability 
- [MODIFIED] Supply chain disruptions, component shortages and supplier concentration could adversely affect our business, financial condition and results of operations. We use a wide range of materials (primarily
<!-- STAGE5_END -->
