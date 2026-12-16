---
ticker: SLAB
name: "Silicon Laboratories Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -56.24
quant_composite_score: 21.88
market_cap: 7503444030.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.35
s5_sv_pct: 26.36
s5_dtc: 4.86
s5_pc_vol: 0.08
s5_em_5d_pct: 1.31
s5_div: -0.104
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: df79c237a8b9759e980832727f1f1a1fb7506c554232b983fdc967505eae2f0a
---

# Silicon Laboratories Inc. (SLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.24 / 21.88 |
| Market Cap | $7.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 224.76 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.234 / 0.775 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.28%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.35 | 26.36% | 4.86 | 0.08 | 1.31% | -0.1039 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SLAB surged to 46% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
