---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 38.35
quant_composite_score: 69.17
market_cap: 23004359000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 49.05
s5_dtc: 6.17
s5_pc_vol: 1.81
s5_em_5d_pct: 4.61
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f18e7aaee92adf0fb6f34f650f8bcd58563f2914902cf5dcd9706aa09b042f8f
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.35 / 69.17 |
| Market Cap | $23.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 435.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.648 / 0.304 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3498 / 0.3626 / 0.965 |
| Primary 0.45d Spread / OI / DTE | 36.41% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.2013 / -0.0124 |
| 25d Call Wing (Spread / OI) | 87.90% / 0.0 |
| 25d Put Wing (Spread / OI) | 70.65% / 2.0 |
| Risk Note |  | convexity_gate: spread 36.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.62%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 49.05% | 6.17 | 1.8095 | 4.61% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.40) while the share price fell 1.8% on Dec 22
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 1.8% on Dec 17
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.1% with significantly lower volume (0 vs 507.19K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
