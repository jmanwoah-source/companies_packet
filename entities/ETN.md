---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -75.46
quant_composite_score: 12.27
market_cap: 124463745000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.51
s5_sv_pct: 28.02
s5_dtc: 2.67
s5_pc_vol: 0.892
s5_em_5d_pct: 6.6
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 27ab6b389b27c49f2f36771134e70fc9d792797edd80352494edc94a3f1677fe
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.46 / 12.27 |
| Market Cap | $124.46B (Sweet Spot $2B-$80B: No) |
| Price | 320.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.203 / 1.039 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4476 / 0.5744 / 0.779 |
| Primary 0.45d Spread / OI / DTE | 19.72% / 253 / 30 |
| 25d Skew Norm / 5d Delta | 0.2051 / 0.1216 |
| 25d Call Wing (Spread / OI) | 48.06% / 261.0 |
| 25d Put Wing (Spread / OI) | 10.10% / 356.0 |
| Risk Note |  | convexity_gate: spread 19.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.51 | 28.02% | 2.67 | 0.8925 | 6.6% | -0.0032 | 0.0 |

### PRO Anomalies
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (2 Dems, 1 Rep); trades dated 2026-11-02 to 2026-12-01
- **[medium] `analyst_target_divergence`:** Analyst mean target $452.65 was 47% above ETN's recorded price of $306.34 (26 analysts)
- **[medium] `price_sentiment_divergence`:** ETN price down 3.5% with significantly lower volume (0 vs 2.73M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
