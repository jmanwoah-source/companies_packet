---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -64.61
quant_composite_score: 17.69
market_cap: 67429218560.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 18.49
s5_dtc: 1.44
s5_pc_vol: 0.669
s5_em_5d_pct: 5.78
s5_div: 0.154
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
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
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 998a7a3f52dc5dee6d5f10e5ec7589e56c455ce9f3f074ac34fd547476fa1bd8
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.61 / 17.69 |
| Market Cap | $67.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 267.52 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.308 / 0.962 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4790 / 0.6464 / 0.741 |
| Primary 0.45d Spread / OI / DTE | 8.96% / 59 / 53 |
| 25d Skew Norm / 5d Delta | 0.1061 / -0.0093 |
| 25d Call Wing (Spread / OI) | 34.78% / 3.0 |
| 25d Put Wing (Spread / OI) | 35.14% / 2.0 |
| Risk Note |  | convexity_gate: OI 59 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 18.49% | 1.44 | 0.6687 | 5.78% | 0.154 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** NXPI has a large call open-interest wall at the $320 strike for 2027-01-15: 13,456 contracts, 18% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 1.56M vs 4.71M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 2.13M vs 4.95M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
