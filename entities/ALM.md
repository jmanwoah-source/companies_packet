---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -31.54
quant_composite_score: 34.23
market_cap: 2082666280.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 30.17
s5_dtc: 4.62
s5_pc_vol: 0.168
s5_em_5d_pct: 13.4
s5_div: 0.195
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
wiki_state_hash: bb0c7ab69d565aa0319ec108577a01a6e0369e2cf9a537da2e8181b748e81ef4
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.54 / 34.23 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.34 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.402 / 0.679 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9083 / 1.0254 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 11.76% / 89 / 48 |
| 25d Skew Norm / 5d Delta | 0.0873 / N/A |
| 25d Call Wing (Spread / OI) | 22.22% / 336.0 |
| 25d Put Wing (Spread / OI) | 11.76% / 100.0 |
| Risk Note |  | convexity_gate: OI 89 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (3.19%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 30.17% | 4.62 | 0.1676 | 13.4% | 0.1945 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.58 sits 180% above current price $7.34 for ALM (13 analysts)
- **[medium] `sentiment_anomaly`:** ALM showing significant sentiment anomaly: -1.00 (2.2σ below its recent baseline)
- **[medium] `price_sentiment_divergence`:** ALM price up 8.3% with significantly lower volume (2.52M vs 6.36M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
