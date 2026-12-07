---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 87.47
quant_composite_score: 93.73
market_cap: 90921094434.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.17
s5_sv_pct: 35.09
s5_dtc: 2.73
s5_pc_vol: 3.66
s5_em_5d_pct: 5.09
s5_div: -0.183
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 730c2235d47247b9b199e4e565e07fdf66930e8d172ba7591054201c984e7fe3
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 87.47 / 93.73 |
| Market Cap | $90.92B (Sweet Spot $2B-$80B: No) |
| Price | 228.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.196 / 0.046 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3721 / 0.3910 / 0.952 |
| Primary 0.45d Spread / OI / DTE | 39.13% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0118 / 0.0446 |
| 25d Call Wing (Spread / OI) | 79.78% / 0.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 0.0 |
| Risk Note |  | convexity_gate: spread 39.1%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.17 | 35.09% | 2.73 | 3.6605 | 5.09% | -0.1828 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ARXS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $296.29 was 29% above HWM's recorded price of $228.64 (21 analysts)
- **[medium] `sentiment_anomaly`:** HWM showing significant sentiment anomaly: -0.50 (2.2σ below its recent baseline)
- **[medium] `sentiment_3std_deviation`:** HWM Sentiment is significantly below, 3.4 standard deviations below baseline (current: -0.50, baseline: 0.48)

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
