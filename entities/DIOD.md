---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 13.86
quant_composite_score: 56.93
market_cap: 3673544508.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.24
s5_sv_pct: 57.32
s5_dtc: 3.3
s5_pc_vol: 2.444
s5_em_5d_pct: 10.93
s5_div: 0.031
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 2ff19940832c4d08f25aec98cd768f5d48ceb5ae137adc4a364c44e135807c25
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 13.86 / 56.93 |
| Market Cap | $3.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 79.77 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.594 / 0.475 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6919 / 1.1706 / 0.591 |
| Primary 0.45d Spread / OI / DTE | 56.14% / 0 / 46 |
| 25d Skew Norm / 5d Delta | -0.0147 / N/A |
| 25d Call Wing (Spread / OI) | 98.18% / 18.0 |
| 25d Put Wing (Spread / OI) | 32.43% / 30.0 |
| Risk Note |  | convexity_gate: spread 56.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.24 | 57.32% | 3.3 | 2.4444 | 10.93% | 0.0311 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALGM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $121.40 sits 52% above current price $79.77 for DIOD (5 analysts)
- **[medium] `price_sentiment_divergence`:** DIOD price up 5.4% with significantly lower volume (219.72K vs 498.40K average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** DIOD shows unusual volume drop: 219.72K vs 498.40K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
