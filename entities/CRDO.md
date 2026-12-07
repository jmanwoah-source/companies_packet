---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 86.38
quant_composite_score: 93.19
market_cap: 19334652910.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.62
s5_sv_pct: 52.39
s5_dtc: 1.03
s5_pc_vol: 0.622
s5_em_5d_pct: 13.54
s5_div: 0.183
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e5cccea5cacebb1ad2bef168a60bd90b50d69cd7fb2a83d1dff694415c18c318
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 86.38 / 93.19 |
| Market Cap | $19.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.325 / 0.213 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8841 / 1.4000 / 0.631 |
| Primary 0.45d Spread / OI / DTE | 34.15% / 17 / 46 |
| 25d Skew Norm / 5d Delta | 0.0425 / -0.0082 |
| 25d Call Wing (Spread / OI) | 36.14% / 6.0 |
| 25d Put Wing (Spread / OI) | 29.57% / 1.0 |
| Risk Note |  | convexity_gate: spread 34.1%; OI 17 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -6, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: XSD (1.91%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.62 | 52.39% | 1.03 | 0.6216 | 13.54% | 0.1826 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CRDO sentiment reads bullish (0.33) while the share price fell 6.1% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $213.10 was 108% above CRDO's recorded price of $102.25 (19 analysts)
- **[high] `mentions_3std_deviation`:** CRDO Mentions is significantly above, 4.1 standard deviations above baseline (current: 68.00, baseline: 13.14)
<!-- STAGE5_END -->
