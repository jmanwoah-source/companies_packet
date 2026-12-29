---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -56.18
quant_composite_score: 21.91
market_cap: 176400200000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.97
s5_sv_pct: 45.98
s5_dtc: 4.62
s5_pc_vol: 0.902
s5_em_5d_pct: 6.46
s5_div: 0.049
s5_wc_mat: 0.706
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3fde966dc77da0b2c24d458ecdae0adbb0430c106b975f5fb6508e09f0ab5287
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.18 / 21.91 |
| Market Cap | $176.40B (Sweet Spot $2B-$80B: No) |
| Price | 164.86 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.279 / 0.819 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5173 / 0.5712 / 0.906 |
| Primary 0.45d Spread / OI / DTE | 9.05% / 1102 / 52 |
| 25d Skew Norm / 5d Delta | 0.0288 / -0.0314 |
| 25d Call Wing (Spread / OI) | 11.04% / 2446.0 |
| 25d Put Wing (Spread / OI) | 8.43% / 2248.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.42%), XSD (2.56%), ROBO (1.28%), QTUM (1.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.97 | 45.98% | 4.62 | 0.9022 | 6.46% | 0.049 | 0.706 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** QCOM shows unusual volume drop: 4.25M vs 9.53M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** QCOM put/call volume ratio fell to the 1st percentile of its 1-year range (0.17): call activity is unusually dominant relative to this stock's own history.
- **[high] `company_kpi_trend`:** QCOM: Free Cash Flow down 49.2% year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
