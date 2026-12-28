---
ticker: ASX
name: "ASE Technology Holding Co., Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.62
quant_composite_score: 5.19
market_cap: 66230550454.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.86
s5_sv_pct: 41.7
s5_dtc: 1.42
s5_pc_vol: 0.202
s5_em_5d_pct: 7.91
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0f92d381210bf605c946eb5f8c762a0f3e3b9e016804d91fbc2ca6345b8bc4d7
---

# ASE Technology Holding Co., Ltd. (ASX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.62 / 5.19 |
| Market Cap | $66.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.034 / 1.269 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5767 / 0.7567 / 0.762 |
| Primary 0.45d Spread / OI / DTE | 35.56% / 154 / 53 |
| 25d Skew Norm / 5d Delta | 0.1611 / 0.0906 |
| 25d Call Wing (Spread / OI) | 62.50% / 91.0 |
| 25d Put Wing (Spread / OI) | 44.44% / 26.0 |
| Risk Note |  | convexity_gate: spread 35.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMKR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.86 | 41.7% | 1.42 | 0.2019 | 7.91% | None | None |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ASX surged to 12% of volume, well above its 20-day avg of 7%
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.99 was 71% above ASX's recorded price of $30.89 (3 analysts)
- **[medium] `options_oi_wall_concentration`:** ASX has a large call open-interest wall at the $37.50 strike for 2027-01-15: 17,417 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
