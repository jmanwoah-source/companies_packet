---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 67.17
quant_composite_score: 83.58
market_cap: 21721603163.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.38
s5_sv_pct: 43.14
s5_dtc: 1.03
s5_pc_vol: 0.55
s5_em_5d_pct: 12.85
s5_div: 0.146
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 44d5fff4cb3830ad6fa4ca0a03f274a874cebb60240948a714dad55d53601283
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 67.17 / 83.58 |
| Market Cap | $21.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 115.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.994 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8318 / 1.5413 / 0.540 |
| Primary 0.45d Spread / OI / DTE | 58.46% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0507 / -0.0708 |
| 25d Call Wing (Spread / OI) | 79.17% / 0.0 |
| 25d Put Wing (Spread / OI) | 118.18% / 0.0 |
| Risk Note |  | convexity_gate: spread 58.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -2, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.38 | 43.14% | 1.03 | 0.5497 | 12.85% | 0.1459 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Dec 1 print (after close), 3 of 20 covering firms have moved so far: 2 lowered their target (Mizuho's Vijay Rakesh to $200, Needham's Quinn Bolton to $200), 1 published a price target (B of A Securities's Vivek Arya to $140). 17 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $213.10 sat 88% above CRDO's price of $113.02 when this signal was computed (19 analysts)
- **[medium] `mentions_3std_deviation`:** CRDO Mentions is significantly above, 3.7 standard deviations above baseline (current: 62.00, baseline: 13.10)
<!-- STAGE5_END -->
