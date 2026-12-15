---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.88
quant_composite_score: 11.06
market_cap: 5921027806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 63.39
s5_dtc: 6.9
s5_pc_vol: 4.416
s5_em_5d_pct: 8.73
s5_div: -0.255
s5_wc_mat: 0.027
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5600343809e00bb0c027f07e47f19a4da7dab99851d0aef8894037b5a5406809
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.88 / 11.06 |
| Market Cap | $5.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 191.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.176 / 1.062 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6308 / 0.7686 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 33.50% / 43 / 31 |
| 25d Skew Norm / 5d Delta | 0.1059 / 0.0295 |
| 25d Call Wing (Spread / OI) | 73.97% / 33.0 |
| 25d Put Wing (Spread / OI) | 63.16% / 10.0 |
| Risk Note |  | convexity_gate: spread 33.5%; OI 43 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.69%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 63.39% | 6.9 | 4.4157 | 8.73% | -0.2547 | 0.027 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** PI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 95th percentile of its 1-year range (4.42): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PI surged to 128% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
