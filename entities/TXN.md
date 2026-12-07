---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.49
quant_composite_score: 64.74
market_cap: 257856756300.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 51.04
s5_dtc: 2.65
s5_pc_vol: 0.749
s5_em_5d_pct: 6.53
s5_div: 0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 836778ba7d654314db9bce17340bae5cdb270dede49a69f5a632d126624c6e28
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.49 / 64.74 |
| Market Cap | $257.86B (Sweet Spot $2B-$80B: No) |
| Price | 282.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.747 / 0.488 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4778 / 0.7968 / 0.600 |
| Primary 0.45d Spread / OI / DTE | 19.40% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1101 / -0.0083 |
| 25d Call Wing (Spread / OI) | 33.99% / 0.0 |
| 25d Put Wing (Spread / OI) | 34.90% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 51.04% | 2.65 | 0.7492 | 6.53% | 0.029 | 0.0 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in TXN rose 36% to 24.90M shares (2.8% of float, ~2.7 days to cover)
- **[medium] `sentiment_price_divergence`:** TXN sentiment reads bullish (0.29) while the share price fell 2.5% on Dec 6
- **[medium] `price_sentiment_divergence`:** TXN price up 3.4% with lower than average volume (5.41M vs 8.47M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
