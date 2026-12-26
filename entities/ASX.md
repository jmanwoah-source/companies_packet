---
ticker: ASX
name: "ASE Technology Holding Co., Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.8
quant_composite_score: 7.1
market_cap: 66230550454.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 41.7
s5_dtc: 1.42
s5_pc_vol: 0.202
s5_em_5d_pct: 7.91
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 4177e2bca5f560437dd8c83a13e13c2d2ad94abb4ad84e65fa11778eaee0d8d6
---

# ASE Technology Holding Co., Ltd. (ASX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.80 / 7.10 |
| Market Cap | $66.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.133 / 1.226 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5934 / 0.7529 / 0.788 |
| Primary 0.45d Spread / OI / DTE | 19.78% / 153 / 57 |
| 25d Skew Norm / 5d Delta | -0.0059 / -0.0719 |
| 25d Call Wing (Spread / OI) | 66.67% / 91.0 |
| 25d Put Wing (Spread / OI) | 32.00% / 24.0 |
| Risk Note |  | convexity_gate: spread 19.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMKR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 41.7% | 1.42 | 0.2019 | 7.91% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.99 was 71% above ASX's recorded price of $30.89 (3 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ASX surged to 12% of volume, well above its 20-day avg of 7%
- **[medium] `options_oi_wall_concentration`:** ASX has a large call open-interest wall at the $37.50 strike for 2027-01-15: 17,417 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
