---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -52.43
quant_composite_score: 23.78
market_cap: 63817299070.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.35
s5_sv_pct: 50.8
s5_dtc: 1.19
s5_pc_vol: 2.482
s5_em_5d_pct: 7.22
s5_div: 0.073
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: f86491f0bec02710993296d50dd5692dce8ad253d1b1ea1269a983b4182b6a5f
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.43 / 23.78 |
| Market Cap | $63.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 253.19 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.336 / 0.831 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4267 / 0.6335 / 0.673 |
| Primary 0.45d Spread / OI / DTE | 9.58% / 470 / 45 |
| 25d Skew Norm / 5d Delta | 0.1169 / N/A |
| 25d Call Wing (Spread / OI) | 28.10% / 4446.0 |
| 25d Put Wing (Spread / OI) | 16.51% / 363.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.35 | 50.8% | 1.19 | 2.4815 | 7.22% | 0.0734 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NXPI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NXPI price up 4.2% with lower than average volume (4.01M vs 5.03M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** NXPI showing significant sentiment anomaly: -0.67 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
