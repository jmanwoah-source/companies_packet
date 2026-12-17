---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 24.85
quant_composite_score: 62.43
market_cap: 80761963360.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.04
s5_sv_pct: 40.49
s5_dtc: 2.69
s5_pc_vol: 0.729
s5_em_5d_pct: 3.71
s5_div: 0.114
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 25d0cba89feab22de6d3aa737955ec3044017233b8999b15e7fbd02ddc4a2034
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.85 / 62.43 |
| Market Cap | $80.76B (Sweet Spot $2B-$80B: No) |
| Price | 568.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.417 / 0.201 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3123 / 0.2555 / 1.222 |
| Primary 0.45d Spread / OI / DTE | 44.44% / 9 / 43 |
| 25d Skew Norm / 5d Delta | 0.0451 / 0.0396 |
| 25d Call Wing (Spread / OI) | 109.09% / 1.0 |
| 25d Put Wing (Spread / OI) | 75.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.4%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.50%), QTUM (1.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.04 | 40.49% | 2.69 | 0.7288 | 3.71% | 0.1143 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NOC price down 2.5% with significantly lower volume (0 vs 769.24K average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 23% of volume, well above its 20-day avg of 13%
- **[medium] `volume_spike_anomaly`:** NOC shows unusual volume spike: 1.76M vs 768.88K average (2.3x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
