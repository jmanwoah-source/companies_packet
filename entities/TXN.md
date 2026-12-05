---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 36.71
quant_composite_score: 68.36
market_cap: 257856756300.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.86
s5_sv_pct: 44.51
s5_dtc: 2.65
s5_pc_vol: 0.311
s5_em_5d_pct: 6.19
s5_div: -0.018
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: ec706f2468af0c3a96b652cab57c779e9626363f4550b53419edacda4179b6a4
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 36.71 / 68.36 |
| Market Cap | $257.86B (Sweet Spot $2B-$80B: No) |
| Price | 282.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.816 / 0.488 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4662 / 0.8829 / 0.528 |
| Primary 0.45d Spread / OI / DTE | 19.79% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0558 / -0.1275 |
| 25d Call Wing (Spread / OI) | 40.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 38.19% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 52, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.86 | 44.51% | 2.65 | 0.3108 | 6.19% | -0.0184 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]], [[QCOM]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `price_sentiment_divergence`:** TXN price up 3.4% with lower than average volume (5.41M vs 8.47M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** TXN sentiment reads bullish (0.36) while the share price fell 3.4% on Dec 2
<!-- STAGE5_END -->
