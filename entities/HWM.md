---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 72.39
quant_composite_score: 86.2
market_cap: 95593605191.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.79
s5_sv_pct: 30.64
s5_dtc: 3.11
s5_pc_vol: 0.342
s5_em_5d_pct: 4.68
s5_div: 0.108
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: dc61fc992a3e2b1b3721f4098edde788eca3cc74a5a7560b5b0704e1c942904f
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.39 / 86.20 |
| Market Cap | $95.59B (Sweet Spot $2B-$80B: No) |
| Price | 240.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.873 / 0.095 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3512 / 0.3573 / 0.983 |
| Primary 0.45d Spread / OI / DTE | 13.90% / 22 / 58 |
| 25d Skew Norm / 5d Delta | 0.1674 / 0.0748 |
| 25d Call Wing (Spread / OI) | 93.53% / 5.0 |
| 25d Put Wing (Spread / OI) | 51.43% / 3.0 |
| Risk Note |  | convexity_gate: OI 22 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.79 | 30.64% | 3.11 | 0.3419 | 4.68% | 0.1077 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HWM sentiment reads bullish (0.57) while the share price fell 1.1% on Dec 22
- **[medium] `price_sentiment_divergence`:** HWM price up 2.6% with lower than average volume (1.72M vs 2.50M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** HWM price up 2.5% with significantly lower volume (0 vs 2.40M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
