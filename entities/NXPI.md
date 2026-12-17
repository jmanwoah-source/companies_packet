---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.47
quant_composite_score: 7.26
market_cap: 63517356000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.88
s5_sv_pct: 47.52
s5_dtc: 1.44
s5_pc_vol: 1.124
s5_em_5d_pct: 7.22
s5_div: 0.104
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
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
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: dfae25da88e9d9a115a12005d0bc63df72da416f054a70de4c403ec7760f666d
---

# NXP Semiconductors N.V. (NXPI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.47 / 7.26 |
| Market Cap | $63.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 1.207 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4741 / 0.7433 / 0.638 |
| Primary 0.45d Spread / OI / DTE | 23.44% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.0901 / 0.0503 |
| 25d Call Wing (Spread / OI) | 64.29% / 0.0 |
| 25d Put Wing (Spread / OI) | 53.52% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 46, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.88 | 47.52% | 1.44 | 1.1237 | 7.22% | 0.104 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[QCOM]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NXPI price up 4.6% with significantly lower volume (0 vs 5.11M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (0.44) while the share price fell 4.5% on Dec 14
- **[medium] `analyst_target_divergence`:** Analyst mean target $301.25 was 25% above NXPI's recorded price of $240.55 (28 analysts)
<!-- STAGE5_END -->
