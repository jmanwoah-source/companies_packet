---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 0.1
quant_composite_score: 50.05
market_cap: 9644438775.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 48.94
s5_dtc: 4.76
s5_pc_vol: 0.083
s5_em_5d_pct: 7.91
s5_div: null
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: 605dffa40db3a705a85ca3582bba7ae4e4ad9ba78d483cfc1120a2964698ad75
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.10 / 50.05 |
| Market Cap | $9.64B (Sweet Spot $2B-$80B: Yes) |
| Price | 379.65 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.527 / 0.526 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5153 / 0.7687 / 0.670 |
| Primary 0.45d Spread / OI / DTE | 17.84% / 1 / 48 |
| 25d Skew Norm / 5d Delta | 0.1752 / N/A |
| 25d Call Wing (Spread / OI) | 48.59% / 0.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 0.0 |
| Risk Note |  | convexity_gate: OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 48.94% | 4.76 | 0.0833 | 7.91% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.00 sits 25% above current price $379.65 for LFUS (6 analysts)
- **[medium] `sentiment_price_divergence`:** LFUS sentiment reads bearish (-1.00) while the share price rose 4.1% on Nov 27
- **[medium] `sentiment_anomaly`:** LFUS showing significant sentiment anomaly: -1.00 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
