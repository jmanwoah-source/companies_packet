---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 45.55
quant_composite_score: 72.77
market_cap: 80761963360.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -37.44
s5_sv_pct: 54.48
s5_dtc: 2.69
s5_pc_vol: 0.688
s5_em_5d_pct: 3.71
s5_div: 0.125
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0f017428596c3f272b5a5978bf7bb4ad5df64d652c940e4f161f440121891784
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.55 / 72.77 |
| Market Cap | $80.76B (Sweet Spot $2B-$80B: No) |
| Price | 568.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.724 / 0.306 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2465 / 0.2425 / 1.016 |
| Primary 0.45d Spread / OI / DTE | 42.42% / 134 / 30 |
| 25d Skew Norm / 5d Delta | 0.2775 / 0.2720 |
| 25d Call Wing (Spread / OI) | 109.09% / 78.0 |
| 25d Put Wing (Spread / OI) | 89.55% / 0.0 |
| Risk Note |  | convexity_gate: spread 42.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.50%), QTUM (1.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.44 | 54.48% | 2.69 | 0.688 | 3.71% | 0.1248 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 23% of volume, well above its 20-day avg of 13%
- **[medium] `price_sentiment_divergence`:** NOC price down 2.8% with significantly lower volume (0 vs 684.61K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** NOC 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
