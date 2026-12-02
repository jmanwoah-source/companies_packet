---
ticker: ACMR
name: "ACM Research, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 12.91
quant_composite_score: 56.45
market_cap: 2823140177.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.77
s5_sv_pct: 56.13
s5_dtc: 2.1
s5_pc_vol: 0.091
s5_em_5d_pct: 11.82
s5_div: -0.061
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 92d708d22cbdc28df520abd62319da0dfe4564683ec4a99bff7eda6381c6b42a
---

# ACM Research, Inc. (ACMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.91 / 56.45 |
| Market Cap | $2.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.42 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.489 / 0.379 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[AEHR]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.77 | 56.13% | 2.1 | 0.0906 | 11.82% | -0.0608 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LRCX]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $98.60 sits 108% above current price $47.23 for ACMR (10 analysts)
- **[medium] `options_skew_extreme`:** ACMR 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `company_kpi_trend`:** ACMR: EPS (Diluted) down 96.2% year over year, Q3 2025 to Q3 2026 (unfavorable)
<!-- STAGE5_END -->
