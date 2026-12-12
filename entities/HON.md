---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 0.92
quant_composite_score: 50.46
market_cap: 72281576060.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.0
s5_sv_pct: 55.14
s5_dtc: 2.67
s5_pc_vol: 0.525
s5_em_5d_pct: 3.99
s5_div: 0.19
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 22c5b7bced5497760c711c608412bc9d3248e050683ce6c66f0194b8daef159f
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.92 / 50.46 |
| Market Cap | $72.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 227.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.478 / 0.470 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3174 / 0.3125 / 1.016 |
| Primary 0.45d Spread / OI / DTE | 45.00% / 1389 / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 104.48% / 939.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 45.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.78%), GRID (0.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EMR]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.0 | 55.14% | 2.67 | 0.5247 | 3.99% | 0.1896 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.75) while the share price fell 3.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** HON price down 3.7% with significantly lower volume (0 vs 2.73M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HON surged to 175% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
