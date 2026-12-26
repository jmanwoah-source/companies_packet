---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -55.32
quant_composite_score: 22.34
market_cap: 1585369264.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.9
s5_sv_pct: 39.69
s5_dtc: 7.1
s5_pc_vol: 0.564
s5_em_5d_pct: 10.31
s5_div: 0.091
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: de72b52f1dcbcd6a01a04ed67161e8cdbd3cd21a39592760ec81eb058e6331c8
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.32 / 22.34 |
| Market Cap | $1.59B (Sweet Spot $2B-$80B: No) |
| Price | 79.67 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.264 / 0.794 |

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

- Earnings: 2027-02-10 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (2.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.9 | 39.69% | 7.1 | 0.5635 | 10.31% | 0.0908 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $152.74 was 91% above LEU's recorded price of $79.67 (21 analysts)
- **[high] `volume_drop_anomaly`:** LEU shows unusual volume drop: 279.13K vs 940.86K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LEU price up 2.8% with lower than average volume (768.17K vs 971.71K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
