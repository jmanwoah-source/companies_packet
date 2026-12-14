---
ticker: VIAV
name: "Viavi Solutions Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -44.92
quant_composite_score: 27.54
market_cap: 7717036188.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 27.48
s5_dtc: 2.15
s5_pc_vol: 0.449
s5_em_5d_pct: 10.45
s5_div: null
s5_wc_mat: 0.651
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ef7afa8f03142a4e9b9b0a5d21104e204ad6caaf6e5886a9d52c83583cedea37
---

# Viavi Solutions Inc. (VIAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.92 / 27.54 |
| Market Cap | $7.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.423 / 0.835 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7703 / 0.9480 / 0.813 |
| Primary 0.45d Spread / OI / DTE | 55.42% / 20 / 32 |
| 25d Skew Norm / 5d Delta | 0.0473 / -0.0462 |
| 25d Call Wing (Spread / OI) | 94.74% / 232.0 |
| 25d Put Wing (Spread / OI) | 72.73% / 1423.0 |
| Risk Note |  | convexity_gate: spread 55.4%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 27.48% | 2.15 | 0.4493 | 10.45% | None | 0.651 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** VIAV sentiment reads bullish (0.33) while the share price fell 6.7% on Dec 10
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.00 was 78% above VIAV's recorded price of $31.38 (7 analysts)
- **[high] `options_pc_ratio_extreme`:** VIAV put/call volume ratio reached the 99th percentile of its 1-year range (3.27): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.651)
- [MODIFIED] •Uncertainty around timing, investment level and demand for our products used in connection with AI, data centers and related network infrastructure; •Uncertainty around the timing of our customers’ p
- [MODIFIED] •Longer lead times for components and resources for our products, including recent memory chip shortages which lead to higher component prices;
<!-- STAGE5_END -->
