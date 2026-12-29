---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 79.93
quant_composite_score: 89.97
market_cap: 99351496822.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 26.52
s5_sv_pct: 47.92
s5_dtc: 3.9
s5_pc_vol: 0.32
s5_em_5d_pct: 4.4
s5_div: -0.084
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: fe4135ac080eb36777b2f7708125dc579dd56357070d7016e42a3ecf4e1fbee5
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 79.93 / 89.97 |
| Market Cap | $99.35B (Sweet Spot $2B-$80B: No) |
| Price | 249.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.959 / 0.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3559 / 0.3233 / 1.101 |
| Primary 0.45d Spread / OI / DTE | 20.00% / 30 / 52 |
| 25d Skew Norm / 5d Delta | 0.0253 / -0.0836 |
| 25d Call Wing (Spread / OI) | 61.44% / 15.0 |
| 25d Put Wing (Spread / OI) | 48.65% / 4.0 |
| Risk Note |  | convexity_gate: spread 20.0%; OI 30 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14193 chars / No |
| Primary Risk | No bull traps. Fortress balance sheet (AltmanZ 9.42), accelerating organic growth, strong FCF, no dilution. Sentiment dip is noise vs fundamental strength. |
| Tribunal Summary | Risk: Labor disputes, environmental compliance, climate regulation costs. Sentiment anomaly (-0.50) and short vol positioning (41.95%) suggest short-term volatility, but fundamentals (29% rev growth, 32.5% margin) and fortress balance sheet support the long call thesis. No dilution or churn. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 26.52 | 47.92% | 3.9 | 0.3204 | 4.4% | -0.0843 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 33% of volume, well above its 20-day avg of 15%
- **[high] `volume_drop_anomaly`:** HWM shows unusual volume drop: 609.15K vs 2.31M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 25% of volume, well above its 20-day avg of 15%

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
