---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: GOLDEN
net_score: 91.56
quant_composite_score: 95.78
market_cap: 90921094434.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.28
s5_sv_pct: 41.95
s5_dtc: 2.73
s5_pc_vol: 0.206
s5_em_5d_pct: 4.88
s5_div: -0.342
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f3c4dcf17f468c44178565a2387055b23f5d3358d067422f855f7ec9749aade2
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 91.56 / 95.78 |
| Market Cap | $90.92B (Sweet Spot $2B-$80B: No) |
| Price | 228.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.380 / 0.053 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3507 / 0.4572 / 0.767 |
| Primary 0.45d Spread / OI / DTE | 24.60% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0978 / 0.0351 |
| 25d Call Wing (Spread / OI) | 49.41% / 0.0 |
| 25d Put Wing (Spread / OI) | 31.11% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.28 | 41.95% | 2.73 | 0.2058 | 4.88% | -0.3422 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $296.29 was 28% above HWM's $231.35 price on Dec 4 (21 analysts)
- **[medium] `sentiment_anomaly`:** HWM showing significant sentiment anomaly: -0.50 (2.2σ below its recent baseline)
- **[medium] `sentiment_3std_deviation`:** HWM Sentiment is significantly below, 3.4 standard deviations below baseline (current: -0.50, baseline: 0.48)

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
