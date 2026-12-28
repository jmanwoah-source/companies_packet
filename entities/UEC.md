---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -66.01
quant_composite_score: 17.0
market_cap: 2949133541.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 44.79
s5_dtc: 5.31
s5_pc_vol: 0.345
s5_em_5d_pct: 10.1
s5_div: -0.246
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 3bb7c415d2d9027998ce0e467a6b310ae829a281718cfdd1bd4f2e2ea95434c3
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.01 / 17.00 |
| Market Cap | $2.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.95 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.177 / 0.851 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 53 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 6.90% / 2190.0 |
| 25d Put Wing (Spread / OI) | 13.33% / 1029.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (3.82%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 44.79% | 5.31 | 0.3452 | 10.1% | -0.2459 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $12.50 was 110% above UEC's recorded price of $5.95 (11 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on UEC surged to 30% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** UEC price up 2.9% with significantly lower volume (7.21M vs 14.50M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
