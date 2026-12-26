---
ticker: CRDO
name: "Credo Technology Group Holding Ltd"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 47.02
quant_composite_score: 73.51
market_cap: 17803008034.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.37
s5_sv_pct: 46.06
s5_dtc: 1.32
s5_pc_vol: 0.511
s5_em_5d_pct: 10.52
s5_div: 0.189
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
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
wiki_state_hash: 8a01eb10ab7637e72fb7fc8caf7dc6047d32cf35b9deb9316e4597c57dd2fc73
---

# Credo Technology Group Holding Ltd (CRDO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.02 / 73.51 |
| Market Cap | $17.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.771 / 0.337 |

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
- Constituent ETFs: XSD (2.58%)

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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[MRVL]], [[MTSI]], [[MXL]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.37 | 46.06% | 1.32 | 0.5111 | 10.52% | 0.1889 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]], [[MTSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.01 was 109% above CRDO's recorded price of $94.15 (21 analysts)
- **[medium] `short_interest_spike`:** Short interest in CRDO rose 26% to 12.49M shares (7.3% of float, ~1.3 days to cover)
- **[medium] `sentiment_price_divergence`:** CRDO sentiment reads bullish (0.29) while the share price fell 2.9% on Dec 24
<!-- STAGE5_END -->
