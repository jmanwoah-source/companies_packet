---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.59
quant_composite_score: 7.21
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
s5_d30: -18.41
s5_sv_pct: 41.25
s5_dtc: 1.19
s5_pc_vol: 0.166
s5_em_5d_pct: 7.15
s5_div: -0.062
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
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
wiki_state_hash: d18d5291a76d9439be05b94b771b7166d35505c30bf02a48a665bf70abea836e
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.59 / 7.21 |
| Market Cap | $67.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 268.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.091 / 1.177 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4690 / 0.7095 / 0.661 |
| Primary 0.45d Spread / OI / DTE | 19.35% / 486 / 37 |
| 25d Skew Norm / 5d Delta | 0.2313 / N/A |
| 25d Call Wing (Spread / OI) | 39.29% / 6069.0 |
| 25d Put Wing (Spread / OI) | 23.53% / 389.0 |
| Risk Note |  | convexity_gate: spread 19.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.41 | 41.25% | 1.19 | 0.1659 | 7.15% | -0.0622 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]], [[QCOM]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 86% of volume, well above its 20-day avg of 15%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 161% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** NXPI price down 3.8% with significantly lower volume (0 vs 5.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
