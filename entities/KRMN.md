---
ticker: KRMN
name: "Karman Holdings Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -16.51
quant_composite_score: 41.75
market_cap: 4160232843.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.19
s5_sv_pct: 49.46
s5_dtc: 4.1
s5_pc_vol: 0.298
s5_em_5d_pct: 12.03
s5_div: 0.014
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 4d9c39b3a63c3a8ab98f4136d1442095283f73d5ae65ad022191ccd3333a059f
---

# Karman Holdings Inc. (KRMN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.51 / 41.75 |
| Market Cap | $4.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.416 / 0.558 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 38 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 103.45% / 81.0 |
| 25d Put Wing (Spread / OI) | 100.00% / 333.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (0.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[MRCY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.19 | 49.46% | 4.1 | 0.2984 | 12.03% | 0.0139 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRCY]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $65.23 was 118% above KRMN's recorded price of $29.80 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KRMN surged to 320% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** KRMN price down 5.1% with significantly lower volume (0 vs 2.84M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
