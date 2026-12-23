---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 44.83
quant_composite_score: 72.41
market_cap: 10071471610.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.16
s5_sv_pct: 55.9
s5_dtc: 5.77
s5_pc_vol: 1.364
s5_em_5d_pct: 5.78
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: fad0bbf3b08f3927bbee1c8f5f227e59f271ad08208b2cd4f159caf0e550153f
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.83 / 72.41 |
| Market Cap | $10.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 396.46 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.838 / 0.428 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4565 / 0.5223 / 0.874 |
| Primary 0.45d Spread / OI / DTE | 17.39% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.1104 / -0.0340 |
| 25d Call Wing (Spread / OI) | 40.76% / 0.0 |
| 25d Put Wing (Spread / OI) | 38.63% / 18.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.16 | 55.9% | 5.77 | 1.3636 | 5.78% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** LFUS price down 2.2% with lower than average volume (123.49K vs 174.33K average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** LFUS price up 4.3% with significantly lower volume (0 vs 175.83K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.00 was 26% above LFUS's recorded price of $376.45 (6 analysts)
<!-- STAGE5_END -->
