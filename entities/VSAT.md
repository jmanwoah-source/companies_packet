---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -63.68
quant_composite_score: 18.16
market_cap: 8484996736.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.01
s5_sv_pct: 49.04
s5_dtc: 2.62
s5_pc_vol: 0.187
s5_em_5d_pct: 8.32
s5_div: 0.212
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 949887d1038126a430b020eae1c5ca78fbd95caa8627482b14da5a0bcfda4e37
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -63.68 / 18.16 |
| Market Cap | $8.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.126 / 0.766 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7675 / 0.4130 / 1.858 |
| Primary 0.45d Spread / OI / DTE | 31.82% / 432 / 50 |
| 25d Skew Norm / 5d Delta | -0.0817 / N/A |
| 25d Call Wing (Spread / OI) | 63.92% / 639.0 |
| 25d Put Wing (Spread / OI) | 53.47% / 32.0 |
| Risk Note |  | convexity_gate: spread 31.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.01 | 49.04% | 2.62 | 0.1872 | 8.32% | 0.2121 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 77% above VSAT's recorded price of $59.83 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 15,808 contracts, 29% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** VSAT shows unusual volume drop: 1.43M vs 3.33M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
