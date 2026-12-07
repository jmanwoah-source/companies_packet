---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 49.22
quant_composite_score: 74.61
market_cap: 212403662892.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.28
s5_sv_pct: 34.38
s5_dtc: 3.14
s5_pc_vol: 1.895
s5_em_5d_pct: 6.6
s5_div: 0.054
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 42fbafe6f0c8efcada2cc4721daa745c92ef58412ecf2f0a30a5b767c2b85fe0
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.22 / 74.61 |
| Market Cap | $212.40B (Sweet Spot $2B-$80B: No) |
| Price | 85.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.813 / 0.355 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4745 / 0.4760 / 0.997 |
| Primary 0.45d Spread / OI / DTE | 37.29% / 5 / 46 |
| 25d Skew Norm / 5d Delta | 0.0487 / 0.0219 |
| 25d Call Wing (Spread / OI) | 91.71% / 6.0 |
| 25d Put Wing (Spread / OI) | 102.90% / 0.0 |
| Risk Note |  | convexity_gate: spread 37.3%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.28 | 34.38% | 3.14 | 1.8946 | 6.6% | 0.0539 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $157.54 was 84% above BABA's recorded price of $85.38 (40 analysts)
- **[medium] `volume_drop_anomaly`:** BABA shows unusual volume drop: 6.19M vs 13.20M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `analyst_reaction`:** After the Nov 19 print, 6 of 21 covering firms moved in the five sessions that followed: 3 lowered their target (Barclays's Jiong Shao to $155, Jefferies's Thomas Chong to $161, one other), 3 published a price target (Mizuho's Wei Fang to $205, US Tiger Securities's Bo Pei to $140, one other). 15 firms have not published since.
<!-- STAGE5_END -->
