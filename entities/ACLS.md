---
ticker: ACLS
name: "Axcelis Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -51.35
quant_composite_score: 24.33
market_cap: 3100105806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 73.2
s5_dtc: 5.08
s5_pc_vol: 0.902
s5_em_5d_pct: 8.87
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8d65004f860bc109e1ac148a42d5dbfd915099cef4b796b1c09a0581cc698791
---

# Axcelis Technologies, Inc. (ACLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.35 / 24.33 |
| Market Cap | $3.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 100.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.345 / 0.827 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6392 / 0.8061 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 67.96% / 1 / 31 |
| 25d Skew Norm / 5d Delta | -0.0579 / -0.0242 |
| 25d Call Wing (Spread / OI) | 125.66% / 103.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 25.0 |
| Risk Note |  | convexity_gate: spread 68.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AEHR]], [[AMAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 73.2% | 5.08 | 0.9024 | 8.87% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $128.33 was 30% above ACLS's recorded price of $98.26 (3 analysts)
- **[medium] `short_interest_spike`:** Short interest in ACLS rose 32% to 1.76M shares (5.8% of float, ~5.1 days to cover)
- **[medium] `options_skew_extreme`:** ACLS 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
