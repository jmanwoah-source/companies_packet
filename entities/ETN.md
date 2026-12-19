---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -76.26
quant_composite_score: 11.87
market_cap: 130279590000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.69
s5_sv_pct: 45.86
s5_dtc: 2.67
s5_pc_vol: 0.669
s5_em_5d_pct: 5.91
s5_div: 0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a0078e1517c9297bec506c59c7c5f711f1cb245e7c32e6a9e717cbbb11c99574
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.26 / 11.87 |
| Market Cap | $130.28B (Sweet Spot $2B-$80B: No) |
| Price | 335.34 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.179 / 1.031 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3979 / 0.6170 / 0.645 |
| Primary 0.45d Spread / OI / DTE | 16.78% / 0 / 42 |
| 25d Skew Norm / 5d Delta | 0.0716 / -0.0008 |
| 25d Call Wing (Spread / OI) | 41.32% / 44.0 |
| 25d Put Wing (Spread / OI) | 14.57% / 9.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.69 | 45.86% | 2.67 | 0.6688 | 5.91% | 0.0032 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $441.04 was 32% above ETN's recorded price of $331.68 (26 analysts)
- **[medium] `price_sentiment_divergence`:** ETN price up 5.2% with significantly lower volume (0 vs 2.79M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentisense_score_3std_deviation`:** ETN SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 49.93, baseline: 7.92)
<!-- STAGE5_END -->
