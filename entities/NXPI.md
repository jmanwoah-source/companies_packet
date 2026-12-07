---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -73.39
quant_composite_score: 13.3
market_cap: 67701435800.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.23
s5_sv_pct: 36.25
s5_dtc: 1.19
s5_pc_vol: 0.52
s5_em_5d_pct: 6.94
s5_div: -0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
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
wiki_state_hash: 8e665299e612f286e0e0096243c743e9305b40d6baf247482c3e77beebe1e04a
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.39 / 13.30 |
| Market Cap | $67.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 268.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.181 / 0.978 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5005 / 0.7171 / 0.698 |
| Primary 0.45d Spread / OI / DTE | 8.59% / 1019 / 39 |
| 25d Skew Norm / 5d Delta | 0.1399 / 0.0230 |
| 25d Call Wing (Spread / OI) | 23.73% / 6072.0 |
| 25d Put Wing (Spread / OI) | 46.62% / 942.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.23 | 36.25% | 1.19 | 0.5205 | 6.94% | -0.0198 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 22% of volume, well above its 20-day avg of 14%
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.33) while the share price fell 2.5% on Dec 2
- **[medium] `options_skew_extreme`:** NXPI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
