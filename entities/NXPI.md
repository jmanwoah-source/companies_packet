---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.65
quant_composite_score: 10.18
market_cap: 68959180270.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.17
s5_sv_pct: 46.79
s5_dtc: 1.44
s5_pc_vol: 0.244
s5_em_5d_pct: 5.71
s5_div: -0.138
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: 2ff377abb3b2ef058bf915586063ae12dc3e76665c7b5d519ec5caec0973604c
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.65 / 10.18 |
| Market Cap | $68.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 273.59 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.179 / 1.105 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4593 / 0.6453 / 0.712 |
| Primary 0.45d Spread / OI / DTE | 15.07% / 56 / 57 |
| 25d Skew Norm / 5d Delta | 0.0910 / 0.0220 |
| 25d Call Wing (Spread / OI) | 30.00% / 3.0 |
| 25d Put Wing (Spread / OI) | 23.81% / 2.0 |
| Risk Note |  | convexity_gate: OI 56 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 39, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.40%), SMH (1.52%), QTUM (1.28%), GRID (0.32%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.17 | 46.79% | 1.44 | 0.2437 | 5.71% | -0.1376 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[AMBA]], [[MCHP]]

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** NXPI has a large call open-interest wall at the $320 strike for 2027-01-15: 13,456 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** NXPI shows unusual volume drop: 2.13M vs 4.95M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** NXPI price down 2.7% with lower than average volume (3.84M vs 5.17M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
