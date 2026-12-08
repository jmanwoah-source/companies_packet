---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 46.33
quant_composite_score: 73.16
market_cap: 19334652910.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.65
s5_sv_pct: 39.34
s5_dtc: 1.03
s5_pc_vol: 0.471
s5_em_5d_pct: 14.3
s5_div: 0.198
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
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
wiki_state_hash: f21b7f083e6dd18067a8a8c22ac250ff6e203003d1c103e068c853a8c28ffba3
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.33 / 73.16 |
| Market Cap | $19.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.25 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.810 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0135 / 1.3761 / 0.737 |
| Primary 0.45d Spread / OI / DTE | 14.12% / 1782 / 38 |
| 25d Skew Norm / 5d Delta | 0.0708 / 0.0201 |
| 25d Call Wing (Spread / OI) | 9.23% / 588.0 |
| 25d Put Wing (Spread / OI) | 9.38% / 1214.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -7, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.65 | 39.34% | 1.03 | 0.4713 | 14.3% | 0.1978 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** CRDO fell 21.1% over the 5 sessions to Dec 7. Evercore ISI Group cut its price target to $292 on Sep 2, 89 days before the move began. Of the 5 firms that published a price target on CRDO in the 90 days before the move, 3 had revised downward, 0 had revised upward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $213.10 was 124% above CRDO's recorded price of $94.99 (19 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRDO surged to 56% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
