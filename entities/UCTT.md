---
ticker: UCTT
name: "Ultra Clean Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 4.99
quant_composite_score: 52.5
market_cap: 1727045326.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 37.89
s5_dtc: 3.55
s5_pc_vol: 1.8
s5_em_5d_pct: 11.0
s5_div: 0.129
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6e37c37abe26f2657c3b04c42ffc6ce91d7bac012f85acc0c26d358d1441427d
---

# Ultra Clean Holdings, Inc. (UCTT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 4.99 / 52.50 |
| Market Cap | $1.73B (Sweet Spot $2B-$80B: No) |
| Price | 36.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.489 / 0.447 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7954 / 0.8294 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 47.74% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0542 / N/A |
| 25d Call Wing (Spread / OI) | 145.45% / 8.0 |
| 25d Put Wing (Spread / OI) | 112.73% / 32.0 |
| Risk Note |  | convexity_gate: spread 47.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 37.89% | 3.55 | 1.8 | 11.0% | 0.1287 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.43 was 179% above UCTT's recorded price of $34.90 (7 analysts)
- **[medium] `options_skew_extreme`:** UCTT 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** UCTT shows unusual volume drop: 426.24K vs 895.45K average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
