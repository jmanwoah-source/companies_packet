---
ticker: GFS
name: "GLOBALFOUNDRIES Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.67
quant_composite_score: 64.33
market_cap: 21176304949.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.78
s5_sv_pct: 18.25
s5_dtc: 1.35
s5_pc_vol: 0.225
s5_em_5d_pct: 8.04
s5_div: -0.116
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: e54b03e0fcd448a273f974b8d8ee48b3640ec9b5d5e57c4f9d489997e4040b69
---

# GLOBALFOUNDRIES Inc. (GFS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.67 / 64.33 |
| Market Cap | $21.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 38.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.633 / 0.382 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5588 / 0.7485 / 0.747 |
| Primary 0.45d Spread / OI / DTE | 38.20% / 1165 / 37 |
| 25d Skew Norm / 5d Delta | 0.1335 / N/A |
| 25d Call Wing (Spread / OI) | 62.86% / 3425.0 |
| 25d Put Wing (Spread / OI) | 44.07% / 1212.0 |
| Risk Note |  | convexity_gate: spread 38.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INTC]], [[TSEM]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.78 | 18.25% | 1.35 | 0.2245 | 8.04% | -0.1161 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]], [[TSEM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.32 was 72% above GFS's recorded price of $37.29 (22 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GFS surged to 24% of volume, well above its 20-day avg of 11%
- **[medium] `price_sentiment_divergence`:** GFS price up 2.5% with significantly lower volume (0 vs 3.76M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
