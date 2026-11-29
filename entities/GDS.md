---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: WATCHLIST
net_score: -74.03
quant_composite_score: 12.98
market_cap: 2422857542.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.61
s5_sv_pct: 68.56
s5_dtc: 4.97
s5_pc_vol: 2.307
s5_em_5d_pct: 13.54
s5_div: 0.07
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 4f55262ab630155a01514ad477db8243d5471042bec6f09727af62f6248e09d0
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -74.03 / 12.98 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.189 / 0.998 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8907 / 0.8528 / 1.044 |
| Primary 0.45d Spread / OI / DTE | 36.73% / 225 / 48 |
| 25d Skew Norm / 5d Delta | 0.0357 / N/A |
| 25d Call Wing (Spread / OI) | 93.33% / 159.0 |
| 25d Put Wing (Spread / OI) | 47.06% / 367.0 |
| Risk Note |  | convexity_gate: spread 36.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -3, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.61 | 68.56% | 4.97 | 2.3065 | 13.54% | 0.0702 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $41.24 sits 205% above current price $13.49 for GDS (16 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GDS surged to 31% of volume, well above its 20-day avg of 20%
- **[medium] `options_oi_wall_concentration`:** GDS has a large call open-interest wall at the $35 strike for 2026-12-18: 11,157 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
