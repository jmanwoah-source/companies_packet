---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -75.25
quant_composite_score: 12.38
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
s5_d30: 18.25
s5_sv_pct: 34.95
s5_dtc: 2.67
s5_pc_vol: 0.784
s5_em_5d_pct: 4.81
s5_div: 0.01
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: 004f21687f4037d53e252d4f523eecbe5e2f5205cc7be50b649fcdb6bcd381c4
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.25 / 12.38 |
| Market Cap | $130.28B (Sweet Spot $2B-$80B: No) |
| Price | 335.34 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.185 / 1.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4212 / 0.4722 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 12.69% / 50 / 57 |
| 25d Skew Norm / 5d Delta | 0.0553 / -0.0163 |
| 25d Call Wing (Spread / OI) | 11.27% / 88.0 |
| 25d Put Wing (Spread / OI) | 35.29% / 61.0 |
| Risk Note |  | convexity_gate: OI 50 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.25 | 34.95% | 2.67 | 0.7845 | 4.81% | 0.0104 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 29% above ETN's recorded price of $335.89 (26 analysts)
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[medium] `price_sentiment_divergence`:** ETN price down 2.3% with significantly lower volume (0 vs 2.90M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
