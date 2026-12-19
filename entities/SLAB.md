---
ticker: SLAB
name: "Silicon Laboratories Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -27.95
quant_composite_score: 36.02
market_cap: 7539499020.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 25.14
s5_dtc: 4.86
s5_pc_vol: 0.011
s5_em_5d_pct: 1.1
s5_div: -0.304
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: 3ba9b9af868aa435acecc397e05b4bf4d1f74e4ef676606a1c222e04a4dee225
---

# Silicon Laboratories Inc. (SLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.95 / 36.02 |
| Market Cap | $7.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 225.84 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.342 / 0.586 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 194.20% / 29.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 25.14% | 4.86 | 0.0107 | 1.1% | -0.3045 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SLAB surged to 46% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
