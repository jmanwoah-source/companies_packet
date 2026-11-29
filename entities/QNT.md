---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -49.6
quant_composite_score: 25.2
market_cap: 8957742549.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.8
s5_sv_pct: 64.34
s5_dtc: 1.74
s5_pc_vol: 9.079
s5_em_5d_pct: 13.2
s5_div: 0.317
s5_wc_mat: 0.256
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: fb0e57a7f68e9ceac0fc94f8e6ff920f60556fced6215fb6f2bd2ab02d2402a1
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.60 / 25.20 |
| Market Cap | $8.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.343 / 0.805 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9154 / 1.4148 / 0.647 |
| Primary 0.45d Spread / OI / DTE | 44.63% / 6 / 48 |
| 25d Skew Norm / 5d Delta | 0.0295 / N/A |
| 25d Call Wing (Spread / OI) | 30.77% / 228.0 |
| 25d Put Wing (Spread / OI) | 16.00% / 568.0 |
| Risk Note |  | convexity_gate: spread 44.6%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.8 | 64.34% | 1.74 | 9.0786 | 13.2% | 0.3171 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 sits 109% above current price $34.02 for QNT (13 analysts)
- **[medium] `price_sentiment_divergence`:** QNT price up 4.7% with lower than average volume (1.48M vs 2.79M average, 0.5x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** QNT fell 20.7% over the 5 sessions to Nov 16. Jefferies cut its price target to $85 on Aug 12, 89 days before the move began. Of the 6 firms that published a price target on QNT in the 90 days before the move, 3 had revised downward, 0 had revised upward and 3 left targets unchanged.
<!-- STAGE5_END -->
