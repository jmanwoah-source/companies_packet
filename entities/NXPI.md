---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -75.72
quant_composite_score: 12.14
market_cap: 68959180270.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -34.84
s5_sv_pct: 49.95
s5_dtc: 1.44
s5_pc_vol: 0.292
s5_em_5d_pct: 6.67
s5_div: -0.084
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: 3d2432ca625ee40a249accd49b35c81adaadd5d11e767b4d0fa17f2040416e82
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.72 / 12.14 |
| Market Cap | $68.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 273.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.186 / 1.027 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4755 / 0.7439 / 0.639 |
| Primary 0.45d Spread / OI / DTE | 19.31% / 52 / 59 |
| 25d Skew Norm / 5d Delta | 0.0736 / -0.0165 |
| 25d Call Wing (Spread / OI) | 45.16% / 3.0 |
| 25d Put Wing (Spread / OI) | 36.27% / 2.0 |
| Risk Note |  | convexity_gate: spread 19.3%; OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -34.84 | 49.95% | 1.44 | 0.292 | 6.67% | -0.0839 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NXPI price up 8.0% with significantly lower volume (0 vs 5.12M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NXPI price up 4.6% with significantly lower volume (0 vs 5.11M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.44) while the share price fell 4.5% on Dec 14
<!-- STAGE5_END -->
