---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -81.07
quant_composite_score: 9.46
market_cap: 8941538555.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.77
s5_sv_pct: 62.87
s5_dtc: 6.72
s5_pc_vol: 0.185
s5_em_5d_pct: 9.69
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b20ccac76717cb56a1f24246f1aefac2885a29a1dda80929e7e935b0201d4d02
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.07 / 9.46 |
| Market Cap | $8.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.066 / 1.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7308 / 0.6858 / 1.066 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 104 / 58 |
| 25d Skew Norm / 5d Delta | 0.0870 / 0.0518 |
| 25d Call Wing (Spread / OI) | 59.26% / 169.0 |
| 25d Put Wing (Spread / OI) | 35.62% / 43.0 |
| Risk Note |  | convexity_gate: spread 40.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.77 | 62.87% | 6.72 | 0.185 | 9.69% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 65% above VSAT's recorded price of $64.34 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,486 contracts, 52% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 40% of volume, well above its 20-day avg of 24%
<!-- STAGE5_END -->
