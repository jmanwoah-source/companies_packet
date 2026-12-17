---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -4.47
quant_composite_score: 47.77
market_cap: 3967600000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.16
s5_sv_pct: 55.94
s5_dtc: 2.21
s5_pc_vol: 0.263
s5_em_5d_pct: 14.91
s5_div: -0.143
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c1c758c5eb525cef184b887010c11356b9a74ba13ef733d4d854bb4ca1229fd7
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.47 / 47.77 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.498 / 0.536 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8874 / 1.4020 / 0.633 |
| Primary 0.45d Spread / OI / DTE | 25.35% / 526 / 29 |
| 25d Skew Norm / 5d Delta | 0.1153 / -0.0924 |
| 25d Call Wing (Spread / OI) | 37.21% / 989.0 |
| 25d Put Wing (Spread / OI) | 17.60% / 241.0 |
| Risk Note |  | convexity_gate: spread 25.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.16 | 55.94% | 2.21 | 0.2626 | 14.91% | -0.1433 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTSI]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 88% above MXL's recorded price of $48.25 (11 analysts)
- **[medium] `price_sentiment_divergence`:** MXL price up 12.0% with significantly lower volume (0 vs 1.58M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 24% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
