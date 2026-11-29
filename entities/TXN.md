---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.55
quant_composite_score: 44.23
market_cap: 257546074500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.73
s5_sv_pct: 39.53
s5_dtc: 2.65
s5_pc_vol: 1.634
s5_em_5d_pct: 7.29
s5_div: -0.025
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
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
- signal/sympathy_lag
wiki_state_hash: 0f6f886a3e60a45f0f7f43bf24eaca320a63eedb325f3762140b9cd9459714fd
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.55 / 44.23 |
| Market Cap | $257.55B (Sweet Spot $2B-$80B: No) |
| Price | 281.85 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.484 / 0.583 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4767 / 0.7344 / 0.649 |
| Primary 0.45d Spread / OI / DTE | 16.49% / 723 / 48 |
| 25d Skew Norm / 5d Delta | 0.1833 / N/A |
| 25d Call Wing (Spread / OI) | 28.57% / 4103.0 |
| 25d Put Wing (Spread / OI) | 20.20% / 1011.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (6.34%), XSD (3.39%), QTUM (1.45%), GRID (1.26%)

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.73 | 39.53% | 2.65 | 1.6336 | 7.29% | -0.0251 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QCOM]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `trending_stock_bullish`:** TXN is trending bullish with a 4.2% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $339.66 sits 25% above current price $270.19 for TXN (29 analysts)
<!-- STAGE5_END -->
