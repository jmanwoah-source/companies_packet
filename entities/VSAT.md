---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -79.33
quant_composite_score: 10.33
market_cap: 8947106138.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.71
s5_sv_pct: 76.86
s5_dtc: 6.72
s5_pc_vol: 0.199
s5_em_5d_pct: 11.96
s5_div: -0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: eaaf283e1e7eaf9d73df2c2276e542be7fc6bd82d41c60aaf46fd76bf3b1962c
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.33 / 10.33 |
| Market Cap | $8.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.102 / 1.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8396 / 0.8465 / 0.992 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 667 / 29 |
| 25d Skew Norm / 5d Delta | -0.1184 / -0.0153 |
| 25d Call Wing (Spread / OI) | 30.00% / 533.0 |
| 25d Put Wing (Spread / OI) | 29.33% / 1079.0 |
| Risk Note |  | convexity_gate: spread 28.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.71 | 76.86% | 6.72 | 0.1993 | 11.96% | -0.0195 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 68% above VSAT's recorded price of $63.71 (10 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 40% of volume, well above its 20-day avg of 24%
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,332 contracts, 49% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
