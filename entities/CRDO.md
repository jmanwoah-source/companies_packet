---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 65.75
quant_composite_score: 82.88
market_cap: 16713838344.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 44.82
s5_dtc: 1.29
s5_pc_vol: 0.562
s5_em_5d_pct: 13.06
s5_div: -0.241
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 1fd8c0fa6f55a5d30264b0018e266ac6abff258f9decf447329f4a878de1ddaa
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.75 / 82.88 |
| Market Cap | $16.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 88.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.979 / 0.309 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9910 / 1.3057 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 17.20% / 186 / 32 |
| 25d Skew Norm / 5d Delta | 0.0409 / -0.0795 |
| 25d Call Wing (Spread / OI) | 12.35% / 1914.0 |
| 25d Put Wing (Spread / OI) | 15.09% / 1064.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -13, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: XSD (1.65%)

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 44.82% | 1.29 | 0.5625 | 13.06% | -0.2409 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MXL]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $202.86 was 129% above CRDO's recorded price of $88.39 (20 analysts)
- **[medium] `options_pc_ratio_extreme`:** CRDO put/call volume ratio reached the 95th percentile of its 1-year range (1.43): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_called_it`:** CRDO fell 23.6% over the 5 sessions to Dec 10. Vijay Rakesh at Mizuho Securities cut its price target to $245 on Sep 21, 73 days before the move began. Of the 4 firms that published a price target on CRDO in the 90 days before the move, 3 had revised downward, 0 had revised upward and 1 left targets unchanged.
<!-- STAGE5_END -->
