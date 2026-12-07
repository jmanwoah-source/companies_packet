---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 48.27
quant_composite_score: 74.14
market_cap: 3847051507.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 53.27
s5_dtc: 3.3
s5_pc_vol: 2.091
s5_em_5d_pct: 9.9
s5_div: 0.062
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2bc0991b3f3a17dc33f0cc0a417604a7cd524b850da17ed22099f0f85bd11b34
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.27 / 74.14 |
| Market Cap | $3.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.883 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6972 / 1.0817 / 0.644 |
| Primary 0.45d Spread / OI / DTE | 55.86% / 0 / 39 |
| 25d Skew Norm / 5d Delta | 0.0878 / -0.0345 |
| 25d Call Wing (Spread / OI) | 120.00% / 24.0 |
| 25d Put Wing (Spread / OI) | 70.34% / 5.0 |
| Risk Note |  | convexity_gate: spread 55.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 53.27% | 3.3 | 2.0909 | 9.9% | 0.062 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $121.40 was 44% above DIOD's recorded price of $84.18 (5 analysts)
- **[medium] `mentions_3std_deviation`:** DIOD Mentions is significantly above, 3.1 standard deviations above baseline (current: 20.00, baseline: 5.85)
- **[medium] `mention_anomaly`:** DIOD experiencing significant mention volume spike: 20 mentions (2.6σ above its recent baseline)
<!-- STAGE5_END -->
