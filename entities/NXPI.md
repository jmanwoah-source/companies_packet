---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.1
quant_composite_score: 7.45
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
s5_d30: -30.54
s5_sv_pct: 54.23
s5_dtc: 1.19
s5_pc_vol: 1.219
s5_em_5d_pct: 7.22
s5_div: -0.091
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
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
- signal/sympathy_lag
wiki_state_hash: 20feee493ff4b1ac8c2aa6838fc43a0b0def0544f2e7abb6002f2136f6db163e
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.10 / 7.45 |
| Market Cap | $67.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 268.60 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.090 / 1.161 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5065 / 0.7171 / 0.706 |
| Primary 0.45d Spread / OI / DTE | 11.60% / 1038 / 38 |
| 25d Skew Norm / 5d Delta | 0.1050 / N/A |
| 25d Call Wing (Spread / OI) | 54.55% / 6072.0 |
| 25d Put Wing (Spread / OI) | 11.76% / 842.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.54 | 54.23% | 1.19 | 1.2189 | 7.22% | -0.0909 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]], [[QCOM]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 161% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** NXPI price down 3.8% with significantly lower volume (0 vs 5.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 22% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
