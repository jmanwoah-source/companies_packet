---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 72.23
quant_composite_score: 86.11
market_cap: 99351496822.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.91
s5_sv_pct: 68.32
s5_dtc: 3.9
s5_pc_vol: 0.67
s5_em_5d_pct: 4.26
s5_div: 0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: ca6eadb18117c5e414be9764bba90ba539effecbed595b83597b34ef7926fb21
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.23 / 86.11 |
| Market Cap | $99.35B (Sweet Spot $2B-$80B: No) |
| Price | 249.84 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.803 / 0.027 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3546 / 0.3323 / 1.067 |
| Primary 0.45d Spread / OI / DTE | 13.59% / 23 / 57 |
| 25d Skew Norm / 5d Delta | 0.1089 / 0.0163 |
| 25d Call Wing (Spread / OI) | 22.73% / 15.0 |
| 25d Put Wing (Spread / OI) | 33.60% / 3.0 |
| Risk Note |  | convexity_gate: OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 52, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.91 | 68.32% | 3.9 | 0.6702 | 4.26% | 0.0415 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 33% of volume, well above its 20-day avg of 15%
- **[high] `volume_drop_anomaly`:** HWM shows unusual volume drop: 609.15K vs 2.31M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 25% of volume, well above its 20-day avg of 15%

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
