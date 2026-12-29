---
ticker: HIMX
name: "Himax Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 53.08
quant_composite_score: 76.54
market_cap: 1348312315.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 43.25
s5_dtc: 3.31
s5_pc_vol: 2.129
s5_em_5d_pct: 9.14
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: e5f6205e8d827bad44829fe82d91a1edaf54f937f333eb59e41463ba60139128
---

# Himax Technologies, Inc. (HIMX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.08 / 76.54 |
| Market Cap | $1.35B (Sweet Spot $2B-$80B: No) |
| Price | 7.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.557 / 0.055 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8150 / 0.5223 / 1.560 |
| Primary 0.45d Spread / OI / DTE | 45.16% / 47 / 52 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 54.55% / 21.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 45.2%; OI 47 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 43.25% | 3.31 | 2.1287 | 9.14% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $19.60 was 154% above HIMX's recorded price of $7.70 (2 analysts)
- **[medium] `options_oi_wall_concentration`:** HIMX has a large call open-interest wall at the $10 strike for 2027-01-15: 13,518 contracts, 18% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentisense_score_3std_deviation`:** HIMX SentiSense Score is significantly below, 3.3 standard deviations below baseline (current: -9.54, baseline: 3.60)
<!-- STAGE5_END -->
