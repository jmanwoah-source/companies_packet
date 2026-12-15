---
ticker: NXPI
name: "NXP Semiconductors N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.65
quant_composite_score: 10.17
market_cap: 63517356000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.67
s5_sv_pct: 47.97
s5_dtc: 1.44
s5_pc_vol: 1.172
s5_em_5d_pct: 7.91
s5_div: -0.002
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: d286165aa0c2b22efdc79baea5e326ab108aba533e5dc6b6015509d6599d4fce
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
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.156 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5714 / 0.7376 / 0.775 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 617 / 31 |
| 25d Skew Norm / 5d Delta | 0.0312 / 0.0067 |
| 25d Call Wing (Spread / OI) | 42.86% / 511.0 |
| 25d Put Wing (Spread / OI) | 22.58% / 631.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[AMBA]], [[MCHP]], [[QCOM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.67 | 47.97% | 1.44 | 1.1722 | 7.91% | -0.0016 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]], [[QCOM]], [[TXN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $301.25 was 25% above NXPI's recorded price of $240.55 (28 analysts)
- **[medium] `sentiment_price_divergence`:** NXPI sentiment reads bullish (1.00) while the share price fell 4.5% on Dec 14
- **[medium] `options_skew_extreme`:** NXPI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
