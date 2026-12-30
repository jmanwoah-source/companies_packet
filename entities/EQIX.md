---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -44.28
quant_composite_score: 27.86
market_cap: 106210486368.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.42
s5_sv_pct: 50.55
s5_dtc: 3.08
s5_pc_vol: 0.544
s5_em_5d_pct: 3.58
s5_div: 0.401
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 5c1696ce51d1e400c54471dd12311516a3eeebe526794b0c351f6f4038612298
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.28 / 27.86 |
| Market Cap | $106.21B (Sweet Spot $2B-$80B: No) |
| Price | 1072.96 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.204 / 0.608 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3136 / 0.2575 / 1.218 |
| Primary 0.45d Spread / OI / DTE | 18.36% / 25 / 51 |
| 25d Skew Norm / 5d Delta | 0.0922 / -0.0367 |
| 25d Call Wing (Spread / OI) | 49.22% / 71.0 |
| 25d Put Wing (Spread / OI) | 45.13% / 81.0 |
| Risk Note |  | convexity_gate: OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.12%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.42 | 50.55% | 3.08 | 0.5445 | 3.58% | 0.4005 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** EQIX shows unusual volume drop: 238.00K vs 494.30K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 28% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
<!-- STAGE5_END -->
