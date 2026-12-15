---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 87.27
quant_composite_score: 93.63
market_cap: 93076414289.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.83
s5_sv_pct: 57.33
s5_dtc: 3.11
s5_pc_vol: 0.476
s5_em_5d_pct: 5.5
s5_div: 0.101
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 140cb6772c151b16a38df91c9b31be5fce64e2c2a9ddfd7eee76352594115001
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 87.27 / 93.63 |
| Market Cap | $93.08B (Sweet Spot $2B-$80B: No) |
| Price | 234.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.200 / 0.058 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3853 / 0.4331 / 0.890 |
| Primary 0.45d Spread / OI / DTE | 12.72% / 685 / 31 |
| 25d Skew Norm / 5d Delta | 0.0724 / 0.0284 |
| 25d Call Wing (Spread / OI) | 12.00% / 968.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 1688.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.83 | 57.33% | 3.11 | 0.4758 | 5.5% | 0.101 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HWM 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $296.76 was 26% above HWM's recorded price of $234.27 (21 analysts)
- **[medium] `price_sentiment_divergence`:** HWM price down 4.8% with significantly lower volume (0 vs 2.60M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
