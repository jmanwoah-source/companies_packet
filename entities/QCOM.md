---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -67.91
quant_composite_score: 16.05
market_cap: 173307900000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.67
s5_sv_pct: 49.41
s5_dtc: 2.22
s5_pc_vol: 0.509
s5_em_5d_pct: 7.42
s5_div: -0.025
s5_wc_mat: 0.706
s5_updated: "2026-12-07"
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
- signal/sympathy_lag
wiki_state_hash: 950d54219d622f51c8a3364dfb7640c6182f1c683ccc12282b3e49445a95822d
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.91 / 16.05 |
| Market Cap | $173.31B (Sweet Spot $2B-$80B: No) |
| Price | 161.97 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.203 / 0.907 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5660 / 0.6422 / 0.881 |
| Primary 0.45d Spread / OI / DTE | 9.18% / 3851 / 39 |
| 25d Skew Norm / 5d Delta | 0.0837 / -0.0113 |
| 25d Call Wing (Spread / OI) | 5.97% / 6249.0 |
| 25d Put Wing (Spread / OI) | 14.71% / 4154.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.67 | 49.41% | 2.22 | 0.5086 | 7.42% | -0.025 | 0.706 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SWKS]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in QCOM rose 23% to 35.69M shares (3.3% of float, ~2.2 days to cover)
- **[medium] `sentiment_price_divergence`:** QCOM sentiment reads bullish (0.29) while the share price fell 1.8% on Dec 6
- **[medium] `options_pc_ratio_extreme`:** QCOM put/call volume ratio reached the 95th percentile of its 1-year range (1.57): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
