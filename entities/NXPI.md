---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.65
quant_composite_score: 10.17
market_cap: 63517356000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.07
s5_sv_pct: 53.41
s5_dtc: 1.44
s5_pc_vol: 1.58
s5_em_5d_pct: 7.56
s5_div: 0.01
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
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
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8052a1b5d138fa0b37ede0150a3b6a916e00a8d72babce8a431953dfe5f93183
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.65 / 10.17 |
| Market Cap | $63.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.156 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5474 / 0.7209 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 15.94% / 1067 / 35 |
| 25d Skew Norm / 5d Delta | 0.0398 / N/A |
| 25d Call Wing (Spread / OI) | 37.50% / 6058.0 |
| 25d Put Wing (Spread / OI) | 35.62% / 828.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.60%), SMH (1.58%), QTUM (1.25%), GRID (0.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.78) and strong fundamentals (PiotroskiF 8) provide a valuation floor and liquidity cushion, contradicting the distress thesis required for a high-conviction PUT. |
| Tribunal Summary | The PUT thesis relies on distress, but NXPI exhibits a fortress balance sheet (AltmanZ 3.78) and strong operational fundamentals (PiotroskiF 8). While revenue declined, the company is actively acquiring (TTTech, Kinara) to drive growth in automotive/IoT. The strong financial position acts as a floor against the severe downside required for the PUT to profit, creating a significant bear-trap risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.07 | 53.41% | 1.44 | 1.5802 | 7.56% | 0.0097 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.29) while the share price fell 4.1% on Dec 10
- **[medium] `price_sentiment_divergence`:** NXPI price down 4.1% with significantly lower volume (0 vs 5.34M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NXPI surged to 88% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
