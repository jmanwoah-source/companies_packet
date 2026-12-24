---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 56.59
quant_composite_score: 78.29
market_cap: 2526984040.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 66.24
s5_dtc: 6.98
s5_pc_vol: 0.682
s5_em_5d_pct: 7.42
s5_div: 0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8fd9c2d68c0987d09e98c8fcb438c0f32a4acec77273343d8e2e481aa7364d17
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.59 / 78.29 |
| Market Cap | $2.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.672 / 0.127 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7123 / 0.7368 / 0.967 |
| Primary 0.45d Spread / OI / DTE | 106.25% / 2 / 57 |
| 25d Skew Norm / 5d Delta | -0.3866 / N/A |
| 25d Call Wing (Spread / OI) | 182.22% / 1.0 |
| 25d Put Wing (Spread / OI) | 177.01% / 0.0 |
| Risk Note |  | convexity_gate: spread 106.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 66.24% | 6.98 | 0.6818 | 7.42% | 0.0437 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]], [[NVTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 26% above POWI's recorded price of $46.23 (4 analysts)
- **[medium] `price_sentiment_divergence`:** POWI price up 7.0% with significantly lower volume (0 vs 772.95K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** POWI 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
