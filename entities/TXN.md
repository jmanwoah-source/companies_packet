---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 14.2
quant_composite_score: 57.1
market_cap: 257546074500.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.81
s5_sv_pct: 44.59
s5_dtc: 2.65
s5_pc_vol: 1.103
s5_em_5d_pct: 5.98
s5_div: -0.017
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 4c136e7d4e183990125a4dde9d6929ec8970ac2e94f729632127f3d4ad4aaff6
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.20 / 57.10 |
| Market Cap | $257.55B (Sweet Spot $2B-$80B: No) |
| Price | 281.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.656 / 0.534 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4255 / 0.8718 / 0.488 |
| Primary 0.45d Spread / OI / DTE | 19.69% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1184 / -0.0649 |
| 25d Call Wing (Spread / OI) | 45.91% / 0.0 |
| 25d Put Wing (Spread / OI) | 34.37% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.81 | 44.59% | 2.65 | 1.1025 | 5.98% | -0.0169 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `sentiment_price_divergence`:** TXN sentiment reads bullish (0.36) while the share price fell 3.4% on Dec 2
- **[medium] `trending_stock_bearish`:** TXN is trending bearish with a -3.4% price move and negative sentiment shift
<!-- STAGE5_END -->
