---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 84.84
quant_composite_score: 92.42
market_cap: 95593605191.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.43
s5_sv_pct: 52.52
s5_dtc: 3.11
s5_pc_vol: 0.559
s5_em_5d_pct: 4.88
s5_div: 0.205
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 3b0622fe373c83a6b6dd0c8fc6b4c0232e83b77599dbc6ec6a23299d3822b70b
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.84 / 92.42 |
| Market Cap | $95.59B (Sweet Spot $2B-$80B: No) |
| Price | 240.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 1.123 / 0.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3610 / 0.4040 / 0.894 |
| Primary 0.45d Spread / OI / DTE | 11.40% / 7 / 60 |
| 25d Skew Norm / 5d Delta | 0.0335 / 0.0968 |
| 25d Call Wing (Spread / OI) | 74.42% / 3.0 |
| 25d Put Wing (Spread / OI) | 27.34% / 1.0 |
| Risk Note |  | convexity_gate: OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.43 | 52.52% | 3.11 | 0.5595 | 4.88% | 0.2055 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HWM price up 2.5% with significantly lower volume (0 vs 2.40M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $296.76 was 26% above HWM's recorded price of $234.94 (21 analysts)
- **[medium] `sentiment_price_divergence`:** HWM sentiment reads bullish (0.40) while the share price fell 1.0% on Dec 15

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
