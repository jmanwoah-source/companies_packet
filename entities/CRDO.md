---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 36.4
quant_composite_score: 68.2
market_cap: 19364907624.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 22.63
s5_sv_pct: 42.02
s5_dtc: 1.29
s5_pc_vol: 0.918
s5_em_5d_pct: 11.13
s5_div: 0.168
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c9d87f43f189536432d96cc6efb9626f673ca6fd68bf083956689e1a11cf45e1
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 36.40 / 68.20 |
| Market Cap | $19.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 102.41 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.723 / 0.398 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7722 / 1.0255 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 9.63% / 344 / 57 |
| 25d Skew Norm / 5d Delta | 0.0540 / 0.0457 |
| 25d Call Wing (Spread / OI) | 15.00% / 683.0 |
| 25d Put Wing (Spread / OI) | 9.71% / 6601.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.63 | 42.02% | 1.29 | 0.9177 | 11.13% | 0.1678 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.01 was 103% above CRDO's recorded price of $96.99 (21 analysts)
- **[medium] `price_sentiment_divergence`:** CRDO price up 3.9% with lower than average volume (5.13M vs 7.78M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** CRDO price down 7.5% with lower than average volume (6.41M vs 8.72M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
