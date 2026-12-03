---
ticker: VIAV
name: "Viavi Solutions Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -49.83
quant_composite_score: 25.08
market_cap: 6922707734.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.93
s5_sv_pct: 29.96
s5_dtc: 1.41
s5_pc_vol: 3.623
s5_em_5d_pct: 11.34
s5_div: 0.111
s5_wc_mat: 0.651
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: f56d09def6e89f7c52e12497908394bc34538939774663d088c559e1562fec97
---

# Viavi Solutions Inc. (VIAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.83 / 25.08 |
| Market Cap | $6.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.270 / 0.735 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.93 | 29.96% | 1.41 | 3.6231 | 11.34% | 0.1108 | 0.651 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.00 sat 74% above VIAV's price of $32.04 when this signal was computed (7 analysts)
- **[high] `options_pc_ratio_extreme`:** VIAV put/call volume ratio reached the 100th percentile of its 1-year range (3.62): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** VIAV 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.651)
- [MODIFIED] •Uncertainty around timing, investment level and demand for our products used in connection with AI, data centers and related network infrastructure; •Uncertainty around the timing of our customers’ p
- [MODIFIED] •Longer lead times for components and resources for our products, including recent memory chip shortages which lead to higher component prices;
<!-- STAGE5_END -->
