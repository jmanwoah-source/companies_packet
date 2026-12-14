---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -45.84
quant_composite_score: 27.08
market_cap: 12126954753.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.51
s5_sv_pct: 64.12
s5_dtc: 3.3
s5_pc_vol: 0.2
s5_em_5d_pct: 4.68
s5_div: -0.334
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0e880add6ca60921b37025c2c67489dfc41f5a06728abecf4e7f5951661d078c
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -45.84 / 27.08 |
| Market Cap | $12.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 52.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.332 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3665 / 0.3233 / 1.133 |
| Primary 0.45d Spread / OI / DTE | 109.09% / 615 / 32 |
| 25d Skew Norm / 5d Delta | -0.1162 / -0.3373 |
| 25d Call Wing (Spread / OI) | 154.29% / 1770.0 |
| 25d Put Wing (Spread / OI) | 166.67% / 359.0 |
| Risk Note |  | convexity_gate: spread 109.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%), GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.51 | 64.12% | 3.3 | 0.2 | 4.68% | -0.3339 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 40% above TRMB's recorded price of $52.90 (11 analysts)
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
