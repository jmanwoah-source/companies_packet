---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 53.55
quant_composite_score: 76.77
market_cap: 21721603163.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 32.04
s5_dtc: 1.03
s5_pc_vol: 0.501
s5_em_5d_pct: 15.67
s5_div: 0.165
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_earnings
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 468ea04453fc55cc1740b9e5b43c2fe8f602d39b7c95dfdec88d2a06835a03a8
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 53.55 / 76.77 |
| Market Cap | $21.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 115.57 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.810 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0505 / 1.5729 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 9.52% / 556 / 48 |
| 25d Skew Norm / 5d Delta | 0.1215 / N/A |
| 25d Call Wing (Spread / OI) | 9.09% / 1027.0 |
| 25d Put Wing (Spread / OI) | 11.54% / 2263.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: 3, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: XSD (2.09%)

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 32.04% | 1.03 | 0.5015 | 15.67% | 0.1651 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $269.05 sits 132% above current price $115.57 for CRDO (19 analysts)
- **[medium] `price_sentiment_divergence`:** CRDO price up 8.2% with lower than average volume (4.82M vs 7.47M average, 0.6x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** CRDO 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
