---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -43.24
quant_composite_score: 28.38
market_cap: 106210486368.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.17
s5_sv_pct: 54.37
s5_dtc: 3.08
s5_pc_vol: 1.741
s5_em_5d_pct: 3.51
s5_div: 0.39
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c7af46b7c5f3a23c0e45c1bed1e309f21dcd5d5d61e82e408449353b19f62c60
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.24 / 28.38 |
| Market Cap | $106.21B (Sweet Spot $2B-$80B: No) |
| Price | 1072.96 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.191 / 0.585 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3132 / 0.2460 / 1.273 |
| Primary 0.45d Spread / OI / DTE | 15.51% / 71 / 50 |
| 25d Skew Norm / 5d Delta | 0.0996 / N/A |
| 25d Call Wing (Spread / OI) | 34.32% / 0.0 |
| 25d Put Wing (Spread / OI) | 31.53% / 28.0 |
| Risk Note |  | convexity_gate: OI 71 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.12%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.17 | 54.37% | 3.08 | 1.7407 | 3.51% | 0.3901 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (1.00) while the share price fell 0.7% on Dec 30
- **[medium] `volume_drop_anomaly`:** EQIX shows unusual volume drop: 238.00K vs 494.30K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 28% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
