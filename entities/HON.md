---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 33.38
quant_composite_score: 66.69
market_cap: 72199062845.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.98
s5_sv_pct: 37.15
s5_dtc: 2.67
s5_pc_vol: 0.523
s5_em_5d_pct: 3.99
s5_div: -0.137
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: f6cc103a6e9736cc8379c9f305e4552cbfb875e4e3bf28266c0123f962bbd9a7
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.38 / 66.69 |
| Market Cap | $72.20B (Sweet Spot $2B-$80B: Yes) |
| Price | 227.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.645 / 0.350 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3156 / 0.3185 / 0.991 |
| Primary 0.45d Spread / OI / DTE | 47.62% / 189 / 59 |
| 25d Skew Norm / 5d Delta | 0.0539 / -0.0756 |
| 25d Call Wing (Spread / OI) | 93.17% / 465.0 |
| 25d Put Wing (Spread / OI) | 102.56% / 76.0 |
| Risk Note |  | convexity_gate: spread 47.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.72%), GRID (0.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EMR]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.98 | 37.15% | 2.67 | 0.5234 | 3.99% | -0.1367 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HON price up 2.4% with significantly lower volume (0 vs 2.58M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.64) while the share price fell 3.1% on Dec 15
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.62) while the share price fell 3.1% on Dec 15
<!-- STAGE5_END -->
