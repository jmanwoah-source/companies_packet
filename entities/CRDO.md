---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 82.77
quant_composite_score: 91.38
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
s5_d30: -13.75
s5_sv_pct: 39.3
s5_dtc: 1.03
s5_pc_vol: 0.491
s5_em_5d_pct: 13.75
s5_div: 0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e138c2ed7fcf0be95110fd85e8471806b5d42981a85ebe4bf9f69b894d8f942a
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 82.77 / 91.38 |
| Market Cap | $21.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 115.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.270 / 0.266 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9103 / 1.5062 / 0.604 |
| Primary 0.45d Spread / OI / DTE | 54.14% / 36 / 49 |
| 25d Skew Norm / 5d Delta | 0.0981 / -0.0234 |
| 25d Call Wing (Spread / OI) | 83.72% / 1.0 |
| 25d Put Wing (Spread / OI) | 52.80% / 1.0 |
| Risk Note |  | convexity_gate: spread 54.1%; OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -3, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.75 | 39.3% | 1.03 | 0.491 | 13.75% | 0.1124 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $213.10 was 87% above CRDO's $113.55 price on Dec 4 (19 analysts)
- **[high] `mentions_3std_deviation`:** CRDO Mentions is significantly above, 4.1 standard deviations above baseline (current: 68.00, baseline: 13.14)
- **[medium] `mention_anomaly`:** CRDO experiencing significant mention volume spike: 68 mentions (3.2σ above its recent baseline)
<!-- STAGE5_END -->
