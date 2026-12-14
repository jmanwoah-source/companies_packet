---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -28.59
quant_composite_score: 35.7
market_cap: 84692868000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.94
s5_sv_pct: 35.76
s5_dtc: 3.77
s5_pc_vol: 0.741
s5_em_5d_pct: 4.61
s5_div: 0.255
s5_wc_mat: 0.123
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8ade574a16f29c8363c92f1e5db353739264c2af286a4a4c0617a553ee9bbaee
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.59 / 35.70 |
| Market Cap | $84.69B (Sweet Spot $2B-$80B: No) |
| Price | 154.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.479 / 0.729 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3233 / 0.4250 / 0.761 |
| Primary 0.45d Spread / OI / DTE | 34.48% / 464 / 32 |
| 25d Skew Norm / 5d Delta | 0.2468 / 0.1461 |
| 25d Call Wing (Spread / OI) | 75.00% / 2744.0 |
| 25d Put Wing (Spread / OI) | 52.99% / 454.0 |
| Risk Note |  | convexity_gate: spread 34.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.94 | 35.76% | 3.77 | 0.741 | 4.61% | 0.2554 | 0.123 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.22) while the share price fell 5.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 151% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
