---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 56.14
quant_composite_score: 78.07
market_cap: 52284889404.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.0
s5_sv_pct: 49.27
s5_dtc: 2.8
s5_pc_vol: 0.622
s5_em_5d_pct: 5.98
s5_div: 0.041
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: db4b8297f035b069be616f70c240c086f4c2a6f795b66887a8d5916c455c5ee2
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.14 / 78.07 |
| Market Cap | $52.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.815 / 0.275 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3978 / 0.4870 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 58.46% / 180 / 38 |
| 25d Skew Norm / 5d Delta | 0.1435 / N/A |
| 25d Call Wing (Spread / OI) | 122.58% / 306.0 |
| 25d Put Wing (Spread / OI) | 73.02% / 213.0 |
| Risk Note |  | convexity_gate: spread 58.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.0 | 49.27% | 2.8 | 0.6217 | 5.98% | 0.0407 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HONA surged to 167% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bearish (-1.00) while the share price rose 0.5% on Dec 6
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,940 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
