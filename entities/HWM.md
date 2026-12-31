---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 80.0
quant_composite_score: 90.0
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
s5_d30: -19.42
s5_sv_pct: 37.63
s5_dtc: 3.9
s5_pc_vol: 0.325
s5_em_5d_pct: 4.61
s5_div: -0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 50e055c11edfdb7be931d440a54a3ceb601d37cd3f5e180a1ee41b3c4d9f6d23
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.00 / 90.00 |
| Market Cap | $99.35B (Sweet Spot $2B-$80B: No) |
| Price | 249.84 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.959 / 0.025 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3670 / 0.3247 / 1.130 |
| Primary 0.45d Spread / OI / DTE | 13.19% / 71 / 50 |
| 25d Skew Norm / 5d Delta | 0.0548 / N/A |
| 25d Call Wing (Spread / OI) | 69.77% / 28.0 |
| 25d Put Wing (Spread / OI) | 22.61% / 26.0 |
| Risk Note |  | convexity_gate: OI 71 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 47, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.42 | 37.63% | 3.9 | 0.3254 | 4.61% | -0.1795 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HWM sentiment reads bullish (0.44) while the share price fell 1.0% on Dec 30
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 28% of volume, well above its 20-day avg of 16%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HWM surged to 33% of volume, well above its 20-day avg of 15%

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
