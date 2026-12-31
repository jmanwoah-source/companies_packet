---
ticker: VIAV
name: "Viavi Solutions Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -37.48
quant_composite_score: 31.26
market_cap: 8228554202.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 48.47
s5_dtc: 2.58
s5_pc_vol: 10.241
s5_em_5d_pct: 9.69
s5_div: null
s5_wc_mat: 0.651
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f8318a092153d5cb7e9593f6ac9652448fb553d402cf3f19360f0f17c7de772e
---

# Viavi Solutions Inc. (VIAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -37.48 / 31.26 |
| Market Cap | $8.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.371 / 0.706 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7854 / 0.6994 / 1.123 |
| Primary 0.45d Spread / OI / DTE | 43.14% / 39 / 50 |
| 25d Skew Norm / 5d Delta | 0.0553 / N/A |
| 25d Call Wing (Spread / OI) | 72.00% / 255.0 |
| 25d Put Wing (Spread / OI) | 64.52% / 154.0 |
| Risk Note |  | convexity_gate: spread 43.1%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 48.47% | 2.58 | 10.2413 | 9.69% | None | 0.651 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.00 was 71% above VIAV's recorded price of $32.56 (7 analysts)
- **[high] `options_pc_ratio_extreme`:** VIAV put/call volume ratio reached the 100th percentile of its 1-year range (10.24): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** VIAV shows unusual volume drop: 1.62M vs 4.06M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.651)
- [MODIFIED] •Uncertainty around timing, investment level and demand for our products used in connection with AI, data centers and related network infrastructure; •Uncertainty around the timing of our customers’ p
- [MODIFIED] •Longer lead times for components and resources for our products, including recent memory chip shortages which lead to higher component prices;
<!-- STAGE5_END -->
