---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.95
quant_composite_score: 11.03
market_cap: 63517356000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 57.2
s5_dtc: 1.44
s5_pc_vol: 1.042
s5_em_5d_pct: 7.29
s5_div: 0.008
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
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
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 6261230c3061c95d0bd62337444bbd6ce3e1032d6284c6e049c81190635c20e2
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.95 / 11.03 |
| Market Cap | $63.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.194 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5710 / 0.7209 / 0.792 |
| Primary 0.45d Spread / OI / DTE | 18.62% / 609 / 32 |
| 25d Skew Norm / 5d Delta | 0.0415 / -0.1898 |
| 25d Call Wing (Spread / OI) | 39.32% / 495.0 |
| 25d Put Wing (Spread / OI) | 20.98% / 628.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.60%), SMH (1.58%), QTUM (1.25%), GRID (0.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 57.2% | 1.44 | 1.0421 | 7.29% | 0.0079 | 0.0 |

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** NXPI shows unusual volume spike: 12.34M vs 5.52M average (2.2x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.29) while the share price fell 4.1% on Dec 10
- **[medium] `price_sentiment_divergence`:** NXPI price down 4.1% with significantly lower volume (0 vs 5.34M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
