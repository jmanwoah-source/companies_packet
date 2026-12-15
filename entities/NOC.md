---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 45.33
quant_composite_score: 72.67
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
s5_d30: -38.3
s5_sv_pct: 30.6
s5_dtc: 2.69
s5_pc_vol: 1.561
s5_em_5d_pct: 3.58
s5_div: 0.094
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: af08ba7375ab049c0da85322ecbf0b9f2d9e8bda97d75256b267d7209f25a696
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.33 / 72.67 |
| Market Cap | $80.76B (Sweet Spot $2B-$80B: No) |
| Price | 568.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.586 / 0.171 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2784 / 0.2194 / 1.269 |
| Primary 0.45d Spread / OI / DTE | 49.03% / 69 / 31 |
| 25d Skew Norm / 5d Delta | 0.0172 / -0.0470 |
| 25d Call Wing (Spread / OI) | 126.96% / 5.0 |
| 25d Put Wing (Spread / OI) | 74.81% / 1564.0 |
| Risk Note |  | convexity_gate: spread 49.0%; OI 69 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.50%), QTUM (1.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.3 | 30.6% | 2.69 | 1.561 | 3.58% | 0.0937 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]], [[LMT]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NOC 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 105% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 96% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
