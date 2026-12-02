---
ticker: GFS
name: "GLOBALFOUNDRIES Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.58
quant_composite_score: 64.79
market_cap: 20693403981.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 21.58
s5_dtc: 1.35
s5_pc_vol: 1.549
s5_em_5d_pct: 8.52
s5_div: 0.203
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: bf9db9c3862430eb53befa459320b33df265a61da1e591a5c916dfda53679f82
---

# GLOBALFOUNDRIES Inc. (GFS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.58 / 64.79 |
| Market Cap | $20.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 37.71 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.552 / 0.293 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INTC]], [[TSEM]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 21.58% | 1.35 | 1.5491 | 8.52% | 0.2031 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]], [[TSEM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.32 sits 58% above current price $40.49 for GFS (22 analysts)
- **[medium] `price_sentiment_divergence`:** GFS price up 4.2% with significantly lower volume (1.61M vs 3.84M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** GFS shows unusual volume drop: 1.61M vs 3.84M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
