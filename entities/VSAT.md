---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -80.59
quant_composite_score: 9.71
market_cap: 9936744045.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.77
s5_sv_pct: 60.6
s5_dtc: 4.73
s5_pc_vol: 0.083
s5_em_5d_pct: 13.2
s5_div: 0.14
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 7b9c4ca5647ec90f56bfc58bc08574d6419b468ff0429b4272d91729c9d6ef88
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.59 / 9.71 |
| Market Cap | $9.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 71.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.109 / 1.056 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0002 / 1.0199 / 0.981 |
| Primary 0.45d Spread / OI / DTE | 27.69% / 3458 / 38 |
| 25d Skew Norm / 5d Delta | -0.0732 / 0.0457 |
| 25d Call Wing (Spread / OI) | 5.26% / 22603.0 |
| 25d Put Wing (Spread / OI) | 14.74% / 2517.0 |
| Risk Note |  | convexity_gate: spread 27.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.77 | 60.6% | 4.73 | 0.0827 | 13.2% | 0.14 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 235% of volume, well above its 20-day avg of 24%
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,173 contracts, 51% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** VSAT 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
