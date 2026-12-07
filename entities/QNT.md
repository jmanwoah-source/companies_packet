---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -35.94
quant_composite_score: 32.03
market_cap: 13565634806.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.1
s5_sv_pct: 58.18
s5_dtc: 1.74
s5_pc_vol: 1.951
s5_em_5d_pct: 16.63
s5_div: -0.123
s5_wc_mat: 0.256
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 6ec47b64c73da9ae5322e4db4e34ac012d0d0b598aced007f41717cf1930d9f0
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.94 / 32.03 |
| Market Cap | $13.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 51.52 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.336 / 0.655 |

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

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.1 | 58.18% | 1.74 | 1.9507 | 16.63% | -0.1235 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** QNT shows unusual volume spike: 10.48M vs 4.16M average (2.5x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 was 38% above QNT's recorded price of $51.52 (13 analysts)
- **[medium] `mentions_3std_deviation`:** QNT Mentions is significantly above, 3.2 standard deviations above baseline (current: 25.00, baseline: 7.93)
<!-- STAGE5_END -->
