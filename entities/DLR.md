---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -62.41
quant_composite_score: 18.79
market_cap: 66074615641.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.54
s5_sv_pct: 81.02
s5_dtc: 3.44
s5_pc_vol: 1.175
s5_em_5d_pct: 3.65
s5_div: -0.034
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 5c59e1416c29fdbb0b0a0eb584dd9477eecad909b64de58b90a856119049a058
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.41 / 18.79 |
| Market Cap | $66.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 174.65 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.198 / 0.820 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3047 / 0.3204 / 0.951 |
| Primary 0.45d Spread / OI / DTE | 17.32% / 20 / 53 |
| 25d Skew Norm / 5d Delta | 0.1063 / -0.0124 |
| 25d Call Wing (Spread / OI) | 33.63% / 25.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 0.0 |
| Risk Note |  | convexity_gate: OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.54 | 81.02% | 3.44 | 1.1753 | 3.65% | -0.0344 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DLR surged to 55% of volume, well above its 20-day avg of 12%
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 27% above DLR's recorded price of $174.65 (33 analysts)
- **[high] `volume_drop_anomaly`:** DLR shows unusual volume drop: 674.86K vs 2.29M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
