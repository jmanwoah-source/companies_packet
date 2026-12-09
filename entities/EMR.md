---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -30.28
quant_composite_score: 34.86
market_cap: 91605228000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.72
s5_sv_pct: 36.57
s5_dtc: 3.32
s5_pc_vol: 0.296
s5_em_5d_pct: 4.54
s5_div: -0.044
s5_wc_mat: 0.123
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 40724822b74bf20e31d6caf9f112e978a1c74abdec1e5e1e8ba980e31947a549
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -30.28 / 34.86 |
| Market Cap | $91.61B (Sweet Spot $2B-$80B: No) |
| Price | 166.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.466 / 0.732 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3226 / 0.3790 / 0.851 |
| Primary 0.45d Spread / OI / DTE | 23.08% / 2785 / 37 |
| 25d Skew Norm / 5d Delta | 0.1007 / 0.1737 |
| 25d Call Wing (Spread / OI) | 40.00% / 1569.0 |
| 25d Put Wing (Spread / OI) | 65.12% / 643.0 |
| Risk Note |  | convexity_gate: spread 23.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.81%), GRID (0.46%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.72 | 36.57% | 3.32 | 0.296 | 4.54% | -0.0436 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 59% of volume, well above its 20-day avg of 17%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 102% of volume, well above its 20-day avg of 17%
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.38) while the share price fell 1.2% on Dec 7
<!-- STAGE5_END -->
