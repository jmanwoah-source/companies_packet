---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -75.61
quant_composite_score: 12.2
market_cap: 130279590000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.14
s5_sv_pct: 38.07
s5_dtc: 2.67
s5_pc_vol: 0.644
s5_em_5d_pct: 5.23
s5_div: -0.047
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b3316e3562b706a1dc51c3b7bddb85b7b15a0d31d39ff99d9fc0a716bc844c2b
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.61 / 12.20 |
| Market Cap | $130.28B (Sweet Spot $2B-$80B: No) |
| Price | 335.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.203 / 1.042 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4050 / 0.5054 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 20.43% / 48 / 58 |
| 25d Skew Norm / 5d Delta | 0.1002 / 0.0286 |
| 25d Call Wing (Spread / OI) | 45.07% / 78.0 |
| 25d Put Wing (Spread / OI) | 23.60% / 53.0 |
| Risk Note |  | convexity_gate: spread 20.4%; OI 48 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.14 | 38.07% | 2.67 | 0.6438 | 5.23% | -0.0467 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 32% above ETN's recorded price of $329.44 (26 analysts)
- **[medium] `price_sentiment_divergence`:** ETN price down 2.3% with significantly lower volume (0 vs 2.90M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
