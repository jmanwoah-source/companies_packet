---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 18.47
quant_composite_score: 59.23
market_cap: 252063454500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.74
s5_sv_pct: 49.33
s5_dtc: 2.66
s5_pc_vol: 1.036
s5_em_5d_pct: 6.87
s5_div: -0.058
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 644ff91f8c45be7a616e6f0a9b8792a0f5668bfe0851924415affbabbf8970f5
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.47 / 59.23 |
| Market Cap | $252.06B (Sweet Spot $2B-$80B: No) |
| Price | 275.85 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.583 / 0.424 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5060 / 0.7998 / 0.633 |
| Primary 0.45d Spread / OI / DTE | 12.18% / 246 / 31 |
| 25d Skew Norm / 5d Delta | 0.0429 / -0.0789 |
| 25d Call Wing (Spread / OI) | 18.82% / 549.0 |
| 25d Put Wing (Spread / OI) | 29.02% / 2344.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (6.47%), XSD (3.30%), QTUM (1.36%), GRID (1.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-03T00:51Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 15% / N/A |
| 10-K Corpus / Degraded | 261 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | The primary structural risk is not immediate insolvency but the potential for margin compression if the cyclical semiconductor upturn reverses, given the company's exposure to industrial and automotive end-markets which are sensitive to macroeconomic slowdowns. |
| Tribunal Summary | Texas Instruments presents a fortress balance sheet with a high Altman Z-score and negligible dilution, making a fundamental collapse unlikely in the near term. However, the long thesis is vulnerable to the cyclical nature of the industrial semiconductor market, where any macroeconomic contraction could lead to sharp inventory destocking by customers. The lack of specific customer concentration data in the provided slice prevents identifying a single point of failure, but the broad exposure to industrial end-markets means the company is a beta play on global manufacturing health. The bear case |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.74 | 49.33% | 2.66 | 1.0362 | 6.87% | -0.0581 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]], [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $339.44 was 29% above TXN's recorded price of $261.85 (18 analysts)
- **[medium] `sentiment_price_divergence`:** TXN sentiment reads bullish (0.27) while the share price fell 5.1% on Dec 14
- **[medium] `options_skew_extreme`:** TXN 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
