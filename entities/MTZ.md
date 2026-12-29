---
ticker: MTZ
name: "MasTec, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -51.51
quant_composite_score: 24.24
market_cap: 15261152318.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.54
s5_sv_pct: 64.75
s5_dtc: 3.51
s5_pc_vol: 0.256
s5_em_5d_pct: 7.84
s5_div: 0.108
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: e1350dc96249e6be9953d93e68d672eed6be4a6b6f9a2b19772d2b8cc8db8836
---

# MasTec, Inc. (MTZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.51 / 24.24 |
| Market Cap | $15.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 190.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.340 / 0.824 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5618 / 0.7853 / 0.715 |
| Primary 0.45d Spread / OI / DTE | 23.33% / 78 / 52 |
| 25d Skew Norm / 5d Delta | 0.0899 / 0.0008 |
| 25d Call Wing (Spread / OI) | 40.00% / 316.0 |
| 25d Put Wing (Spread / OI) | 30.30% / 346.0 |
| Risk Note |  | convexity_gate: spread 23.3%; OI 78 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MYRG]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.54 | 64.75% | 3.51 | 0.2562 | 7.84% | 0.1076 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MYRG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $275.91 was 42% above MTZ's recorded price of $193.76 (23 analysts)
- **[medium] `volume_drop_anomaly`:** MTZ shows unusual volume drop: 554.02K vs 1.44M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** MTZ price up 2.3% with significantly lower volume (0 vs 1.54M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
