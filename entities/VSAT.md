---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -74.83
quant_composite_score: 12.59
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
s5_d30: -43.75
s5_sv_pct: 49.25
s5_dtc: 2.62
s5_pc_vol: 0.154
s5_em_5d_pct: 9.21
s5_div: 0.225
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 250bea6062d1311d5b1df2d155fc6970b12fd351a6522cd1e65c6233eaeff89b
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.83 / 12.59 |
| Market Cap | $8.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 0.948 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7433 / 0.6772 / 1.098 |
| Primary 0.45d Spread / OI / DTE | 27.45% / 176 / 52 |
| 25d Skew Norm / 5d Delta | -0.0237 / 0.0120 |
| 25d Call Wing (Spread / OI) | 35.29% / 545.0 |
| 25d Put Wing (Spread / OI) | 44.71% / 28.0 |
| Risk Note |  | convexity_gate: spread 27.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.75 | 49.25% | 2.62 | 0.1541 | 9.21% | 0.2248 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 78% above VSAT's recorded price of $59.72 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,632 contracts, 53% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** VSAT price down 2.0% with significantly lower volume (1.28M vs 3.45M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
