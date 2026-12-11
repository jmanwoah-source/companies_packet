---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -74.63
quant_composite_score: 12.68
market_cap: 173307900000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.67
s5_sv_pct: 48.2
s5_dtc: 2.41
s5_pc_vol: 2.253
s5_em_5d_pct: 7.63
s5_div: 0.026
s5_wc_mat: 0.706
s5_updated: "2026-12-11"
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
wiki_state_hash: 5f3f67fd6022b4d5652dd0f174947f5d1fbc2886b3f6ab04fd697e7ae64429d7
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.63 / 12.68 |
| Market Cap | $173.31B (Sweet Spot $2B-$80B: No) |
| Price | 161.97 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.219 / 1.039 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5180 / 0.6589 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 15.95% / 4060 / 35 |
| 25d Skew Norm / 5d Delta | 0.0448 / -0.0556 |
| 25d Call Wing (Spread / OI) | 5.48% / 3939.0 |
| 25d Put Wing (Spread / OI) | 10.39% / 6806.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.67 | 48.2% | 2.41 | 2.2533 | 7.63% | 0.0264 | 0.706 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** QCOM sentiment reads bullish (0.30) while the share price fell 5.6% on Dec 10
- **[medium] `options_pc_ratio_extreme`:** QCOM put/call volume ratio reached the 97th percentile of its 1-year range (2.25): put activity is unusually heavy relative to this stock's own history.
- **[high] `trending_stock_bearish`:** QCOM is trending bearish with a -5.6% price move and negative sentiment shift

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
