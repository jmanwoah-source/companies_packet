---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -75.7
quant_composite_score: 12.15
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
s5_d30: 6.57
s5_sv_pct: 75.92
s5_dtc: 6.72
s5_pc_vol: 0.12
s5_em_5d_pct: 12.16
s5_div: -0.093
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 8892da5ded39486d02d175cbf990269e518365d1044ed4ea71e4a924589940f5
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.70 / 12.15 |
| Market Cap | $8.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.133 / 0.974 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9224 / 0.8462 / 1.090 |
| Primary 0.45d Spread / OI / DTE | 40.91% / 3334 / 30 |
| 25d Skew Norm / 5d Delta | -0.0628 / 0.0403 |
| 25d Call Wing (Spread / OI) | 16.95% / 504.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 1081.0 |
| Risk Note |  | convexity_gate: spread 40.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.57 | 75.92% | 6.72 | 0.12 | 12.16% | -0.0929 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 67% above VSAT's recorded price of $64.13 (10 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 39% of volume, well above its 20-day avg of 23%
- **[high] `mentions_3std_deviation`:** VSAT Mentions is significantly above, 4.7 standard deviations above baseline (current: 53.00, baseline: 9.79)
<!-- STAGE5_END -->
