---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -73.9
quant_composite_score: 13.05
market_cap: 8947106138.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.65
s5_sv_pct: 48.48
s5_dtc: 6.72
s5_pc_vol: 0.1
s5_em_5d_pct: 12.37
s5_div: 0.149
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 313cf900b993284808dc04513800cacefceea15baff0d07195f979edac6e0d7b
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.90 / 13.05 |
| Market Cap | $8.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.162 / 0.968 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9568 / 0.8762 / 1.092 |
| Primary 0.45d Spread / OI / DTE | 39.08% / 3302 / 32 |
| 25d Skew Norm / 5d Delta | -0.1697 / -0.0925 |
| 25d Call Wing (Spread / OI) | 55.32% / 5688.0 |
| 25d Put Wing (Spread / OI) | 61.68% / 1032.0 |
| Risk Note |  | convexity_gate: spread 39.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.65 | 48.48% | 6.72 | 0.1002 | 12.37% | 0.1494 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** VSAT 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `volume_spike_anomaly`:** VSAT shows unusual volume spike: 18.41M vs 3.20M average (5.8x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 67% above VSAT's recorded price of $64.28 (10 analysts)
<!-- STAGE5_END -->
