---
ticker: CEVA
name: "CEVA, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.9
quant_composite_score: 10.05
market_cap: 723166396.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 46.51
s5_dtc: 7.43
s5_pc_vol: 0.25
s5_em_5d_pct: 11.89
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 65b20bbba34fcf508d5be62b4e8b98293ce51b6dd8ff3d2df9795b73a7ae9a06
---

# CEVA, Inc. (CEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.90 / 10.05 |
| Market Cap | $723.2M (Sweet Spot $2B-$80B: No) |
| Price | 25.35 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.080 / 1.012 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 128.57% / 9.0 |
| 25d Put Wing (Spread / OI) | 68.85% / 0.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ARM]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 46.51% | 7.43 | 0.25 | 11.89% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ARM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $37.11 was 46% above CEVA's recorded price of $25.35 (9 analysts)
- **[medium] `price_sentiment_divergence`:** CEVA price down 4.1% with significantly lower volume (143.27K vs 371.34K average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** CEVA shows unusual volume drop: 143.27K vs 371.34K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
