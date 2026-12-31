---
ticker: STM
name: "STMicroelectronics N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -62.35
quant_composite_score: 18.82
market_cap: 39993987062.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.24
s5_sv_pct: 41.46
s5_dtc: 1.29
s5_pc_vol: 0.345
s5_em_5d_pct: 8.39
s5_div: 0.156
s5_wc_mat: null
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: dbbcad63a893e6e3f877f62541c0703c7656d0ecf76661c8158872aa9eb43f20
---

# STMicroelectronics N.V. (STM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.35 / 18.82 |
| Market Cap | $39.99B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.239 / 0.860 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5702 / 0.6296 / 0.906 |
| Primary 0.45d Spread / OI / DTE | 20.29% / 404 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 37.84% / 1649.0 |
| Risk Note |  | convexity_gate: spread 20.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: QTUM (1.19%), SMH (1.12%), GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[NXPI]], [[ON]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.24 | 41.46% | 1.29 | 0.3446 | 8.39% | 0.1556 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.27 was 51% above STM's recorded price of $44.28 (13 analysts)
- **[medium] `sentiment_price_divergence`:** STM sentiment reads bullish (0.50) while the share price fell 1.0% on Dec 24
- **[high] `volume_drop_anomaly`:** STM shows unusual volume drop: 2.41M vs 8.24M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
