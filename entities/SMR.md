---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 12.8
quant_composite_score: 56.4
market_cap: 1061513459.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.33
s5_sv_pct: 43.26
s5_dtc: 2.88
s5_pc_vol: 0.138
s5_em_5d_pct: 13.95
s5_div: -0.106
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
wiki_state_hash: 316ea47f893bff3b03cccbf469fa72cd5f2b1b12a3479b265b114b3073a158c4
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.80 / 56.40 |
| Market Cap | $1.06B (Sweet Spot $2B-$80B: No) |
| Price | 3.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.599 / 0.489 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0348 / 1.0978 / 0.943 |
| Primary 0.45d Spread / OI / DTE | 36.84% / 3 / 46 |
| 25d Skew Norm / 5d Delta | 0.1049 / 0.0584 |
| 25d Call Wing (Spread / OI) | 48.28% / 0.0 |
| 25d Put Wing (Spread / OI) | 62.86% / 0.0 |
| Risk Note |  | convexity_gate: spread 36.8%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.33 | 43.26% | 2.88 | 0.1379 | 13.95% | -0.1063 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.09 was 127% above SMR's recorded price of $3.56 (16 analysts)
- **[medium] `options_oi_wall_concentration`:** SMR has a large put open-interest wall at the $2.50 strike for 2026-12-11: 22,409 contracts, 18% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** SMR sentiment reads bearish (-0.22) while the share price rose 7.1% on Nov 27
<!-- STAGE5_END -->
