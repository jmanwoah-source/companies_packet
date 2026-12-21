---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 44.43
quant_composite_score: 72.21
market_cap: 19364907624.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 49.15
s5_sv_pct: 47.38
s5_dtc: 1.29
s5_pc_vol: 0.598
s5_em_5d_pct: 12.16
s5_div: -0.073
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 1ea0398fee29263168c976e2f6a2b39ba358e08f63f292a4ea8f6e992f9e75a0
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.43 / 72.21 |
| Market Cap | $19.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.41 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.790 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7770 / 1.4541 / 0.534 |
| Primary 0.45d Spread / OI / DTE | 17.20% / 188 / 60 |
| 25d Skew Norm / 5d Delta | 0.1014 / 0.0274 |
| 25d Call Wing (Spread / OI) | 55.42% / 483.0 |
| 25d Put Wing (Spread / OI) | 21.85% / 531.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.78%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 33.0% |
| Primary Risk | Severe gross margin erosion (-368 bps QoQ) combined with extreme customer concentration (top 10 = 90% of revenue) and no long-term purchase commitments creates a high probability of revenue volatility and margin compression if a single major customer shifts volume or pricing. |
| Tribunal Summary | Credo's revenue growth is heavily dependent on a handful of hyperscale customers, with the top 10 accounting for 90% of total revenue and no long-term purchase commitments to secure future volumes. The recent 368 bps decline in gross margin suggests that the company is facing pricing pressure or cost inflation that is not being offset by volume growth, threatening the sustainability of its high net income. While the balance sheet is strong (Altman Z 8.16), the lack of backlog visibility and the fabless model's exposure to supply chain and customer capex cycles leave the thesis vulnerable to a  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 49.15 | 47.38% | 1.29 | 0.5984 | 12.16% | -0.0728 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.01 was 83% above CRDO's recorded price of $107.14 (21 analysts)
- **[medium] `price_sentiment_divergence`:** CRDO price up 15.7% with significantly lower volume (0 vs 9.42M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** CRDO put/call volume ratio fell to the 2nd percentile of its 1-year range (0.34): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
