---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -43.87
quant_composite_score: 28.06
market_cap: 8957742549.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.71
s5_sv_pct: 49.46
s5_dtc: 1.74
s5_pc_vol: 0.867
s5_em_5d_pct: 14.5
s5_div: -0.028
s5_wc_mat: 0.256
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: c02cf6cc6951aa441a85716c6f08c409cda2e8dc4056435f35113f475660fa6a
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.87 / 28.06 |
| Market Cap | $8.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.02 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.300 / 0.700 |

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
- Constituent ETFs: QTUM (0.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.71 | 49.46% | 1.74 | 0.8671 | 14.5% | -0.0275 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** QNT shows unusual volume spike: 6.78M vs 3.17M average (2.1x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 sat 61% above QNT's price of $43.99 when this signal was computed (13 analysts)
- **[medium] `sentisense_score_3std_deviation`:** QNT SentiSense Score is significantly above, 3.4 standard deviations above baseline (current: 39.73, baseline: 4.07)
<!-- STAGE5_END -->
