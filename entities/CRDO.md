---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 53.66
quant_composite_score: 76.83
market_cap: 19364907624.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.49
s5_sv_pct: 41.42
s5_dtc: 1.29
s5_pc_vol: 0.67
s5_em_5d_pct: 11.82
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
wiki_state_hash: 4ce8174aa8f992de247493ad885e968ac95719f861da02bd5e0f7b38a41db333
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.66 / 76.83 |
| Market Cap | $19.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.41 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.833 / 0.324 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8070 / 1.1174 / 0.722 |
| Primary 0.45d Spread / OI / DTE | 13.22% / 334 / 58 |
| 25d Skew Norm / 5d Delta | 0.0062 / -0.0021 |
| 25d Call Wing (Spread / OI) | 9.52% / 675.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 594.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.49 | 41.42% | 1.29 | 0.6703 | 11.82% | 0.0199 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]], [[MXL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.01 was 111% above CRDO's recorded price of $93.31 (21 analysts)
- **[medium] `price_sentiment_divergence`:** CRDO price down 7.5% with lower than average volume (6.41M vs 8.72M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** CRDO price up 15.7% with significantly lower volume (0 vs 9.42M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
