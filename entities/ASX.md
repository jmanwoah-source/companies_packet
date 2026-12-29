---
ticker: ASX
name: "ASE Technology Holding Co., Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -87.61
quant_composite_score: 6.2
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
s5_sv_pct: 30.15
s5_dtc: 1.42
s5_pc_vol: 0.15
s5_em_5d_pct: 7.97
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 6fe4cd90ceb1ffae067f33f4b6f78d2550ab8f82da3c5d10ec620e524b537853
---

# ASE Technology Holding Co., Ltd. (ASX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.61 / 6.20 |
| Market Cap | $66.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.065 / 1.220 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5790 / 0.7249 / 0.799 |
| Primary 0.45d Spread / OI / DTE | 21.69% / 154 / 52 |
| 25d Skew Norm / 5d Delta | 0.1385 / 0.1444 |
| 25d Call Wing (Spread / OI) | 18.18% / 94.0 |
| 25d Put Wing (Spread / OI) | 33.33% / 30.0 |
| Risk Note |  | convexity_gate: spread 21.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMKR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.86 | 30.15% | 1.42 | 0.1501 | 7.97% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.99 was 70% above ASX's recorded price of $31.09 (3 analysts)
- **[medium] `options_oi_wall_concentration`:** ASX has a large call open-interest wall at the $37.50 strike for 2027-01-15: 17,422 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ASX surged to 12% of volume, well above its 20-day avg of 7%
<!-- STAGE5_END -->
