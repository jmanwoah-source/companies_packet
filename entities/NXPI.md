---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -65.52
quant_composite_score: 17.24
market_cap: 67429218560.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 53.07
s5_dtc: 1.44
s5_pc_vol: 1.16
s5_em_5d_pct: 6.32
s5_div: 0.012
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 01b3364ac7524537ba49b6c31931ccfe9528062be672d265654ca5c9e04aa109
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.52 / 17.24 |
| Market Cap | $67.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 267.52 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.302 / 0.969 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5068 / 0.6118 / 0.828 |
| Primary 0.45d Spread / OI / DTE | 17.07% / 57 / 50 |
| 25d Skew Norm / 5d Delta | 0.1044 / N/A |
| 25d Call Wing (Spread / OI) | 24.82% / 37.0 |
| 25d Put Wing (Spread / OI) | 21.62% / 48.0 |
| Risk Note |  | convexity_gate: OI 57 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 32, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.58%), SMH (1.75%), QTUM (1.14%), GRID (0.31%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 53.07% | 1.44 | 1.1599 | 6.32% | 0.0118 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[TXN]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.67) while the share price fell 1.1% on Dec 30
- **[medium] `options_oi_wall_concentration`:** NXPI has a large call open-interest wall at the $320 strike for 2027-01-15: 13,455 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 2.02M vs 4.40M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
