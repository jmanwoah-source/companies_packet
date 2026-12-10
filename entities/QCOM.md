---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -82.49
quant_composite_score: 8.76
market_cap: 173307900000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 13.27
s5_sv_pct: 41.22
s5_dtc: 2.41
s5_pc_vol: 0.413
s5_em_5d_pct: 7.42
s5_div: -0.036
s5_wc_mat: 0.706
s5_updated: "2026-12-10"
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
wiki_state_hash: 3aa2e5bfc471839809b373ab111825dab929d8baefc0541ca0ca5e93798a91aa
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.49 / 8.76 |
| Market Cap | $173.31B (Sweet Spot $2B-$80B: No) |
| Price | 161.97 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.157 / 1.153 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5534 / 0.6369 / 0.869 |
| Primary 0.45d Spread / OI / DTE | 1.37% / 3957 / 36 |
| 25d Skew Norm / 5d Delta | 0.0464 / 0.0716 |
| 25d Call Wing (Spread / OI) | 8.38% / 4830.0 |
| 25d Put Wing (Spread / OI) | 1.89% / 6813.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.43%), XSD (2.71%), ROBO (1.44%), QTUM (1.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.27 | 41.22% | 2.41 | 0.4129 | 7.42% | -0.0358 | 0.706 |

### PRO Anomalies
- **[medium] `trending_stock_bearish`:** QCOM is trending bearish with a -3.4% price move and negative sentiment shift
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QCOM surged to 68% of volume, well above its 20-day avg of 14%
- **[medium] `sentiment_price_divergence`:** QCOM sentiment reads bullish (0.39) while the share price fell 2.3% on Dec 9

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
