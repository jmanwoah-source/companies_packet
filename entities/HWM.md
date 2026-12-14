---
ticker: HWM
name: "Howmet Aerospace Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 80.67
quant_composite_score: 90.34
market_cap: 93076414289.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.27
s5_sv_pct: 49.14
s5_dtc: 3.11
s5_pc_vol: 0.261
s5_em_5d_pct: 5.16
s5_div: 0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: a56097b762890079d46a0765ee933e56885f3f0a0d8d9dac28231706d37f8848
---

# Howmet Aerospace Inc. (HWM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.67 / 90.34 |
| Market Cap | $93.08B (Sweet Spot $2B-$80B: No) |
| Price | 234.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.000 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4044 / 0.4326 / 0.935 |
| Primary 0.45d Spread / OI / DTE | 18.87% / 662 / 32 |
| 25d Skew Norm / 5d Delta | 0.1207 / 0.0373 |
| 25d Call Wing (Spread / OI) | 15.87% / 911.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 1661.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ARXS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.27 | 49.14% | 3.11 | 0.2607 | 5.16% | 0.1792 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $296.76 was 26% above HWM's recorded price of $234.27 (21 analysts)
- **[medium] `price_sentiment_divergence`:** HWM price down 4.8% with significantly lower volume (0 vs 2.60M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HWM sentiment reads bullish (1.00) while the share price fell 4.8% on Dec 9

### Active Narratives
- Howmet Aerospace Exceeds Q2 2026 Earnings Expectations *(sent=0.5)*
- Micron Earnings Expected to Drive AI and Memory Stock Market Trend *(sent=0.15384615384615383)*
<!-- STAGE5_END -->
