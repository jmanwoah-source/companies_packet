---
ticker: VIAV
name: "Viavi Solutions Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -54.64
quant_composite_score: 22.68
market_cap: 6922707734.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.77
s5_sv_pct: 36.64
s5_dtc: 1.41
s5_pc_vol: 0.15
s5_em_5d_pct: 12.92
s5_div: 0.253
s5_wc_mat: 0.651
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b619dafe72be208bf57c2e82bbef6d25bc1f902c779e077f7b00bffd727077c6
---

# Viavi Solutions Inc. (VIAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.64 / 22.68 |
| Market Cap | $6.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.324 / 0.845 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7458 / 1.1156 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 53.66% / 12 / 48 |
| 25d Skew Norm / 5d Delta | 0.1181 / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 235.0 |
| 25d Put Wing (Spread / OI) | 45.16% / 120.0 |
| Risk Note |  | convexity_gate: spread 53.7%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.77 | 36.64% | 1.41 | 0.15 | 12.92% | 0.2525 | 0.651 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.00 sits 98% above current price $28.15 for VIAV (7 analysts)
- **[medium] `options_skew_extreme`:** VIAV 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** VIAV price up 3.4% with significantly lower volume (1.37M vs 5.59M average, 0.2x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.651)
- [MODIFIED] •Uncertainty around timing, investment level and demand for our products used in connection with AI, data centers and related network infrastructure; •Uncertainty around the timing of our customers’ p
- [MODIFIED] •Longer lead times for components and resources for our products, including recent memory chip shortages which lead to higher component prices;
<!-- STAGE5_END -->
