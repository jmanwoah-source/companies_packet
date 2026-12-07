---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -48.96
quant_composite_score: 25.52
market_cap: 133170030000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.64
s5_sv_pct: 40.39
s5_dtc: 2.31
s5_pc_vol: 1.354
s5_em_5d_pct: 6.19
s5_div: 0.11
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 21f24bdae09089d06fd60502ec0e0168ca7fdf1adf063b461db9e4fd3380932c
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.96 / 25.52 |
| Market Cap | $133.17B (Sweet Spot $2B-$80B: No) |
| Price | 342.78 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.374 / 0.829 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4493 / 0.5937 / 0.757 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0944 / 0.0436 |
| 25d Call Wing (Spread / OI) | 31.88% / 3.0 |
| 25d Put Wing (Spread / OI) | 15.71% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.63%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.64 | 40.39% | 2.31 | 1.3544 | 6.19% | 0.1098 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $457.93 was 33% above ETN's recorded price of $342.78 (27 analysts)
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.25) while the share price fell 3.3% on Dec 6
- **[medium] `insider_buy_signal`:** 4 insiders at Eaton Corp plc (ETN) bought shares in the past 30 days: 5 trades totaling $820K
<!-- STAGE5_END -->
