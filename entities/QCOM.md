---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.34
quant_composite_score: 11.83
market_cap: 166545500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.52
s5_sv_pct: 45.84
s5_dtc: 2.41
s5_pc_vol: 1.034
s5_em_5d_pct: 7.29
s5_div: -0.044
s5_wc_mat: 0.706
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e7432e15e423c1b4d8eadbb00b9f43959f4e7e249a8b62b501530a6b76c5509a
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.34 / 11.83 |
| Market Cap | $166.55B (Sweet Spot $2B-$80B: No) |
| Price | 155.65 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.207 / 1.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5580 / 0.6681 / 0.835 |
| Primary 0.45d Spread / OI / DTE | 7.65% / 1522 / 32 |
| 25d Skew Norm / 5d Delta | -0.0165 / -0.1347 |
| 25d Call Wing (Spread / OI) | 14.77% / 2195.0 |
| 25d Put Wing (Spread / OI) | 17.48% / 7280.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.52%), XSD (2.75%), ROBO (1.37%), QTUM (1.13%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.52 | 45.84% | 2.41 | 1.0342 | 7.29% | -0.0444 | 0.706 |

### PRO Anomalies
- **[medium] `trending_stock_bearish`:** QCOM is trending bearish with a -3.8% price move and negative sentiment shift
- **[medium] `sentiment_price_divergence`:** QCOM sentiment reads bullish (0.30) while the share price fell 5.6% on Dec 10
- **[medium] `options_pc_ratio_extreme`:** QCOM put/call volume ratio reached the 97th percentile of its 1-year range (2.25): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
