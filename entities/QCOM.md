---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -73.72
quant_composite_score: 13.14
market_cap: 180669500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.59
s5_sv_pct: 41.98
s5_dtc: 2.41
s5_pc_vol: 0.46
s5_em_5d_pct: 6.32
s5_div: 0.095
s5_wc_mat: 0.706
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8676df466afbfd38dfd94f0646b829a0fcaf1702a6a6762227e7a41709a9f329
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.72 / 13.14 |
| Market Cap | $180.67B (Sweet Spot $2B-$80B: No) |
| Price | 168.85 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.221 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4820 / 0.6190 / 0.779 |
| Primary 0.45d Spread / OI / DTE | 13.59% / 1087 / 58 |
| 25d Skew Norm / 5d Delta | 0.0228 / -0.0102 |
| 25d Call Wing (Spread / OI) | 9.52% / 2988.0 |
| 25d Put Wing (Spread / OI) | 14.00% / 954.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.42%), XSD (2.65%), ROBO (1.45%), QTUM (1.18%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.59 | 41.98% | 2.41 | 0.4598 | 6.32% | 0.0949 | 0.706 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NXPI]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** QCOM price down 2.0% with significantly lower volume (0 vs 10.62M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** QCOM price up 6.9% with significantly lower volume (0 vs 10.58M average, 0.0x), weak move that may not be sustainable
- **[high] `trending_stock_bullish`:** QCOM is trending bullish with a 5.9% price move and positive sentiment shift

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
