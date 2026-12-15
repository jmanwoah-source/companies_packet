---
ticker: VIAV
name: "Viavi Solutions Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -36.23
quant_composite_score: 31.89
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
s5_d30: 10.44
s5_sv_pct: 29.31
s5_dtc: 2.15
s5_pc_vol: 0.109
s5_em_5d_pct: 10.86
s5_div: null
s5_wc_mat: 0.651
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 07c33997758fdda6d0d11bdc591b3abe4559df85b686cefec47637a117dfe217
---

# Viavi Solutions Inc. (VIAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -36.23 / 31.89 |
| Market Cap | $7.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.473 / 0.796 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7597 / 0.9258 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 54.12% / 26 / 31 |
| 25d Skew Norm / 5d Delta | -0.0483 / -0.0694 |
| 25d Call Wing (Spread / OI) | 46.15% / 67.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 344.0 |
| Risk Note |  | convexity_gate: spread 54.1%; OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 29.31% | 2.15 | 0.1094 | 10.86% | None | 0.651 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.00 was 80% above VIAV's recorded price of $31.07 (7 analysts)
- **[medium] `sentiment_price_divergence`:** VIAV sentiment reads bullish (0.33) while the share price fell 6.7% on Dec 10
- **[high] `options_pc_ratio_extreme`:** VIAV put/call volume ratio reached the 99th percentile of its 1-year range (3.27): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.651)
- [MODIFIED] •Uncertainty around timing, investment level and demand for our products used in connection with AI, data centers and related network infrastructure; •Uncertainty around the timing of our customers’ p
- [MODIFIED] •Longer lead times for components and resources for our products, including recent memory chip shortages which lead to higher component prices;
<!-- STAGE5_END -->
