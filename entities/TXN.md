---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -0.96
quant_composite_score: 49.52
market_cap: 257856756300.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.67
s5_sv_pct: 34.58
s5_dtc: 2.65
s5_pc_vol: 0.983
s5_em_5d_pct: 6.67
s5_div: 0.068
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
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
wiki_state_hash: 49cebe3bde1361c13834cbe6531ca43d439c3783d7ce8ab41e0942680226ed13
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -0.96 / 49.52 |
| Market Cap | $257.86B (Sweet Spot $2B-$80B: No) |
| Price | 282.19 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.452 / 0.460 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4705 / 0.7996 / 0.588 |
| Primary 0.45d Spread / OI / DTE | 17.90% / 270 / 38 |
| 25d Skew Norm / 5d Delta | 0.1067 / -0.0117 |
| 25d Call Wing (Spread / OI) | 35.18% / 1139.0 |
| 25d Put Wing (Spread / OI) | 15.94% / 1844.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (6.23%), XSD (3.19%), QTUM (1.37%), GRID (1.24%)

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.67 | 34.58% | 2.65 | 0.9825 | 6.67% | 0.0678 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]], [[QCOM]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TXN surged to 109% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `price_sentiment_divergence`:** TXN price down 2.8% with lower than average volume (6.30M vs 8.58M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
