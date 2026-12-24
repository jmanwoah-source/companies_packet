---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -58.49
quant_composite_score: 20.75
market_cap: 1585767248.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 38.5
s5_dtc: 9.33
s5_pc_vol: 0.336
s5_em_5d_pct: 10.65
s5_div: 0.09
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: eca092c8d35586a549f4258ebbb8221482c93f7a11a690eeca0cebb1d42ec346
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.49 / 20.75 |
| Market Cap | $1.59B (Sweet Spot $2B-$80B: No) |
| Price | 79.69 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 0.816 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8439 / 0.8001 / 1.055 |
| Primary 0.45d Spread / OI / DTE | 15.83% / 16 / 57 |
| 25d Skew Norm / 5d Delta | 0.0585 / -0.0234 |
| 25d Call Wing (Spread / OI) | 30.22% / 22.0 |
| 25d Put Wing (Spread / OI) | 19.05% / 27.0 |
| Risk Note |  | convexity_gate: OI 16 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (1.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 38.5% | 9.33 | 0.3362 | 10.65% | 0.0903 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $152.74 was 92% above LEU's recorded price of $79.49 (21 analysts)
- **[medium] `price_sentiment_divergence`:** LEU price up 2.8% with lower than average volume (768.17K vs 971.71K average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** LEU price down 3.1% with lower than average volume (672.54K vs 969.29K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
