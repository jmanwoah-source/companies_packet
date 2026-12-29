---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -71.82
quant_composite_score: 14.09
market_cap: 16856986419.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.63
s5_sv_pct: 47.36
s5_dtc: 1.0
s5_pc_vol: 0.561
s5_em_5d_pct: 13.13
s5_div: 0.205
s5_wc_mat: 0.256
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: f95ec03ce8611c3023507b6fd2bdce59de3089fe0aab232bbff20e507ea09390
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.82 / 14.09 |
| Market Cap | $16.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.262 / 1.030 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9773 / 1.2978 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 42.52% / 156 / 52 |
| 25d Skew Norm / 5d Delta | -0.0855 / -0.0581 |
| 25d Call Wing (Spread / OI) | 39.37% / 93.0 |
| 25d Put Wing (Spread / OI) | 25.64% / 2785.0 |
| Risk Note |  | convexity_gate: spread 42.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.63 | 47.36% | 1.0 | 0.5615 | 13.13% | 0.2048 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QUBT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** QNT sentiment reads bullish (0.09) while the share price fell 7.3% on Dec 28
- **[medium] `price_sentiment_divergence`:** QNT price down 7.3% with significantly lower volume (0 vs 3.26M average, 0.0x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** QNT: Cloud Platform, Research and Support Services Revenue up 222.2% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
