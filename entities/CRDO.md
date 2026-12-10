---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 57.71
quant_composite_score: 78.86
market_cap: 19334652910.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.36
s5_sv_pct: 40.4
s5_dtc: 1.29
s5_pc_vol: 0.604
s5_em_5d_pct: 14.23
s5_div: 0.194
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 1fccba63d1444d49d41a96eaf7287a3ec61707e1ec70801d98e497cb6e9e8919
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.71 / 78.86 |
| Market Cap | $19.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.25 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.851 / 0.291 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9992 / 1.3350 / 0.749 |
| Primary 0.45d Spread / OI / DTE | 6.45% / 500 / 36 |
| 25d Skew Norm / 5d Delta | 0.0516 / -0.0465 |
| 25d Call Wing (Spread / OI) | 36.84% / 768.0 |
| 25d Put Wing (Spread / OI) | 7.41% / 993.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -9, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.36 | 40.4% | 1.29 | 0.6043 | 14.23% | 0.1938 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CRDO sentiment reads bullish (0.33) while the share price fell 5.4% on Dec 9
- **[medium] `analyst_reaction`:** After the Dec 1 print (after close), 3 of 20 covering firms moved in the five sessions that followed: 2 lowered their target (Mizuho's Vijay Rakesh to $200, Needham's Quinn Bolton to $200), 1 published a price target (B of A Securities's Vivek Arya to $140). 17 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $206.59 was 119% above CRDO's recorded price of $94.24 (19 analysts)
<!-- STAGE5_END -->
