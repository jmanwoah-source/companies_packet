---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 7.93
quant_composite_score: 53.97
market_cap: 257546074500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.22
s5_sv_pct: 44.03
s5_dtc: 2.65
s5_pc_vol: 0.749
s5_em_5d_pct: 6.39
s5_div: 0.043
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: 0eba8caa22b6dbf790b873d380d1f52c0af72ac7a55273de8eace1ff62ca61b5
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 7.93 / 53.97 |
| Market Cap | $257.55B (Sweet Spot $2B-$80B: No) |
| Price | 281.85 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.602 / 0.534 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4299 / 0.8617 / 0.499 |
| Primary 0.45d Spread / OI / DTE | 6.35% / 948 / 45 |
| 25d Skew Norm / 5d Delta | 0.0547 / N/A |
| 25d Call Wing (Spread / OI) | 44.44% / 822.0 |
| 25d Put Wing (Spread / OI) | 27.99% / 879.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.22 | 44.03% | 2.65 | 0.7491 | 6.39% | 0.0435 | 0.0 |

### PRO Anomalies
- **[medium] `trending_stock_bullish`:** TXN is trending bullish with a 2.5% price move and positive sentiment shift
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $339.66 sits 25% above current price $270.19 for TXN (29 analysts)
<!-- STAGE5_END -->
