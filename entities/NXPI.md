---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.09
quant_composite_score: 11.45
market_cap: 68959180270.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 13.22
s5_sv_pct: 31.94
s5_dtc: 1.44
s5_pc_vol: 0.085
s5_em_5d_pct: 6.05
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
wiki_state_hash: 0582157574d8f296f520e56d6c922d6efc88de3620d466c83685df1da48f305b
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.09 / 11.45 |
| Market Cap | $68.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 273.59 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.198 / 1.067 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4688 / 0.6937 / 0.676 |
| Primary 0.45d Spread / OI / DTE | 12.35% / 53 / 58 |
| 25d Skew Norm / 5d Delta | 0.1154 / 0.0464 |
| 25d Call Wing (Spread / OI) | 46.62% / 3.0 |
| 25d Put Wing (Spread / OI) | 39.52% / 2.0 |
| Risk Note |  | convexity_gate: OI 53 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.22 | 31.94% | 1.44 | 0.0848 | 6.05% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** NXPI has a large call open-interest wall at the $320 strike for 2027-01-15: 13,458 contracts, 20% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** NXPI price down 2.7% with lower than average volume (3.84M vs 5.17M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NXPI price up 8.0% with significantly lower volume (0 vs 5.12M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
