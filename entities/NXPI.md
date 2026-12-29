---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -60.98
quant_composite_score: 19.51
market_cap: 67429218560.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.96
s5_sv_pct: 38.72
s5_dtc: 1.44
s5_pc_vol: 0.633
s5_em_5d_pct: 6.12
s5_div: 0.099
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 767a577f4d77927ab5d7f7496928e3056c7301866ca5fa6e51e5a997ff25b144
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.98 / 19.51 |
| Market Cap | $67.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 267.52 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.962 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4814 / 0.6339 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 21.50% / 81 / 52 |
| 25d Skew Norm / 5d Delta | 0.0708 / -0.0202 |
| 25d Call Wing (Spread / OI) | 38.17% / 3.0 |
| 25d Put Wing (Spread / OI) | 34.39% / 7.0 |
| Risk Note |  | convexity_gate: spread 21.5%; OI 81 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.96 | 38.72% | 1.44 | 0.6328 | 6.12% | 0.0993 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** NXPI has a large call open-interest wall at the $320 strike for 2027-01-15: 13,456 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 1.90M vs 4.44M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 1.56M vs 4.71M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
