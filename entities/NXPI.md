---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -84.77
quant_composite_score: 7.62
market_cap: 67701435800.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 55.97
s5_dtc: 1.44
s5_pc_vol: 0.759
s5_em_5d_pct: 6.94
s5_div: -0.09
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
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
- signal/sympathy_lag
wiki_state_hash: bcba240e015d55b5d1a7c5b31a3388bfdbc507bea8a1beb8ca22825ad014b471
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.77 / 7.62 |
| Market Cap | $67.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 268.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.113 / 1.174 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5510 / 0.7152 / 0.770 |
| Primary 0.45d Spread / OI / DTE | 20.14% / 1078 / 36 |
| 25d Skew Norm / 5d Delta | 0.0245 / N/A |
| 25d Call Wing (Spread / OI) | 52.43% / 6069.0 |
| 25d Put Wing (Spread / OI) | 27.10% / 822.0 |
| Risk Note |  | convexity_gate: spread 20.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.64%), SMH (1.59%), QTUM (1.32%), GRID (0.32%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 55.97% | 1.44 | 0.7586 | 6.94% | -0.0905 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QCOM]], [[STM]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 88% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.25) while the share price fell 3.1% on Dec 9
- **[medium] `options_skew_extreme`:** NXPI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
