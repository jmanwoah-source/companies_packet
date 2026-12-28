---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -72.4
quant_composite_score: 13.8
market_cap: 8484996736.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 51.19
s5_dtc: 2.62
s5_pc_vol: 0.429
s5_em_5d_pct: 8.94
s5_div: 0.11
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5ae182ce1970aec3f88f4ba7d73939b8400b5cf7d3a6de292f3a5791d1dade76
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.40 / 13.80 |
| Market Cap | $8.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.169 / 0.948 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7209 / 0.7074 / 1.019 |
| Primary 0.45d Spread / OI / DTE | 21.74% / 162 / 53 |
| 25d Skew Norm / 5d Delta | -0.0312 / -0.1182 |
| 25d Call Wing (Spread / OI) | 69.57% / 551.0 |
| 25d Put Wing (Spread / OI) | 33.71% / 27.0 |
| Risk Note |  | convexity_gate: spread 21.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 51.19% | 2.62 | 0.4291 | 8.94% | 0.11 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** VSAT sentiment reads bullish (0.11) while the share price fell 4.6% on Dec 24
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 74% above VSAT's recorded price of $60.96 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,583 contracts, 53% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
