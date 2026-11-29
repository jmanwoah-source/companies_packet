---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -62.36
quant_composite_score: 18.82
market_cap: 63817299070.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.55
s5_sv_pct: 43.78
s5_dtc: 1.19
s5_pc_vol: 0.701
s5_em_5d_pct: 7.77
s5_div: -0.033
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fb2fcf853fa5be78781b9e5b2f80a77b74f8a70e6f2dfcede4e03d0ef31179f8
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -62.36 / 18.82 |
| Market Cap | $63.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 253.19 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.258 / 0.880 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4947 / 0.6109 / 0.810 |
| Primary 0.45d Spread / OI / DTE | 17.83% / 1020 / 48 |
| 25d Skew Norm / 5d Delta | 0.1973 / N/A |
| 25d Call Wing (Spread / OI) | 27.03% / 6020.0 |
| 25d Put Wing (Spread / OI) | 23.59% / 840.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (3.58%), SMH (1.49%), QTUM (1.28%), GRID (0.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.55 | 43.78% | 1.19 | 0.7011 | 7.77% | -0.0333 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QCOM]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NXPI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NXPI price up 4.2% with lower than average volume (4.01M vs 5.03M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** NXPI showing significant sentiment anomaly: -0.67 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
