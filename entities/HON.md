---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -4.23
quant_composite_score: 47.89
market_cap: 72281576060.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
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
wiki_state_hash: 2ef2f7f845f4c5108f6cdd36292981b7eb3277cc9f34ad9a8264e0edfb19fe35
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.23 / 47.89 |
| Market Cap | $72.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 227.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.447 / 0.483 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3045 / 0.3280 / 0.928 |
| Primary 0.45d Spread / OI / DTE | 53.01% / 0 / 42 |
| 25d Skew Norm / 5d Delta | 0.0847 / N/A |
| 25d Call Wing (Spread / OI) | 150.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 104.29% / 0.0 |
| Risk Note |  | convexity_gate: spread 53.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.78%), GRID (0.38%)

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
