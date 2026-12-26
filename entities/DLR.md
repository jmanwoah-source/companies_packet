---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -65.66
quant_composite_score: 17.17
market_cap: 66074615641.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 81.02
s5_dtc: 3.44
s5_pc_vol: 1.175
s5_em_5d_pct: 3.65
s5_div: -0.159
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4f5a5cd8a314e44e6d8ca0f2149f12f3334704eee9e3e64b218e80bd1cb445b5
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.66 / 17.17 |
| Market Cap | $66.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 174.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.181 / 0.850 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2990 / 0.3206 / 0.933 |
| Primary 0.45d Spread / OI / DTE | 26.23% / 20 / 57 |
| 25d Skew Norm / 5d Delta | 0.1224 / 0.0153 |
| 25d Call Wing (Spread / OI) | 26.67% / 16.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 11.0 |
| Risk Note |  | convexity_gate: spread 26.2%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 81.02% | 3.44 | 1.1753 | 3.65% | -0.1593 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 27% above DLR's recorded price of $174.65 (33 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DLR surged to 55% of volume, well above its 20-day avg of 12%
- **[high] `volume_drop_anomaly`:** DLR shows unusual volume drop: 674.86K vs 2.29M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
