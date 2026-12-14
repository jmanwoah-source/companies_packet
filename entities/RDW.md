---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -56.97
quant_composite_score: 21.52
market_cap: 1673965110.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 38.81
s5_dtc: 3.83
s5_pc_vol: 0.697
s5_em_5d_pct: 11.48
s5_div: -0.139
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/retail_crowded
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4a597a3cf6fecf1c95c426b73d199451b123119f975e0106e17e4a28a41fb0f0
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.97 / 21.52 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.69 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.225 / 0.775 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 28.57% / 7718.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 38.81% | 3.83 | 0.6973 | 11.48% | -0.1388 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.64 was 73% above RDW's recorded price of $6.69 (11 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (1.00) while the share price fell 1.7% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 98% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
