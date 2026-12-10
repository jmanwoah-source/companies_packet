---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 12.79
quant_composite_score: 56.4
market_cap: 83363155200.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.95
s5_sv_pct: 25.14
s5_dtc: 2.69
s5_pc_vol: 0.529
s5_em_5d_pct: 3.58
s5_div: -0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9e662956e3e4469d8bdb72e53f126f542a582465f595f2c5fc80268f7bef14c8
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.79 / 56.40 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 586.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.372 / 0.263 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2755 / 0.2141 / 1.287 |
| Primary 0.45d Spread / OI / DTE | 28.39% / 12 / 36 |
| 25d Skew Norm / 5d Delta | 0.0642 / N/A |
| 25d Call Wing (Spread / OI) | 58.33% / 194.0 |
| 25d Put Wing (Spread / OI) | 63.47% / 1.0 |
| Risk Note |  | convexity_gate: spread 28.4%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.75%), QTUM (1.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.95 | 25.14% | 2.69 | 0.5294 | 3.58% | -0.0146 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 105% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 96% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 130% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
