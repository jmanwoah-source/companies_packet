---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.33
quant_composite_score: 22.84
market_cap: 1585767248.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 41.94
s5_dtc: 9.33
s5_pc_vol: 1.474
s5_em_5d_pct: 11.82
s5_div: -0.051
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 17e59d164c4255fd512213c1c76d3cb418f1276601f6bdf6ff904a6d0491191c
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.33 / 22.84 |
| Market Cap | $1.59B (Sweet Spot $2B-$80B: No) |
| Price | 79.69 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.270 / 0.787 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8711 / 0.8290 / 1.051 |
| Primary 0.45d Spread / OI / DTE | 15.00% / 23 / 59 |
| 25d Skew Norm / 5d Delta | 0.0611 / -0.0694 |
| 25d Call Wing (Spread / OI) | 21.14% / 14.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 13.0 |
| Risk Note |  | convexity_gate: OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (1.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 41.94% | 9.33 | 1.4745 | 11.82% | -0.051 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $152.74 was 106% above LEU's recorded price of $74.11 (21 analysts)
- **[medium] `price_sentiment_divergence`:** LEU price up 7.1% with significantly lower volume (0 vs 845.01K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** LEU sentiment reads bullish (0.16) while the share price fell 2.5% on Dec 15
<!-- STAGE5_END -->
