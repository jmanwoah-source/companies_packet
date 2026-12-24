---
ticker: ZBRA
name: "Zebra Technologies Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -18.72
quant_composite_score: 40.64
market_cap: 15482370000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 45.47
s5_dtc: 2.61
s5_pc_vol: 1.177
s5_em_5d_pct: 4.54
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e0faf2ae06e6fb936b82a7ca5b2e354a056bca81f6256d0f9cfb68e3e7857136
---

# Zebra Technologies Corporation (ZBRA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.72 / 40.64 |
| Market Cap | $15.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 328.80 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.300 / 0.461 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4561 / 0.3403 / 1.340 |
| Primary 0.45d Spread / OI / DTE | 16.99% / 13 / 57 |
| 25d Skew Norm / 5d Delta | 0.1368 / -0.0587 |
| 25d Call Wing (Spread / OI) | 61.90% / 10.0 |
| 25d Put Wing (Spread / OI) | 49.48% / 385.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CGNX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 45.47% | 2.61 | 1.1765 | 4.54% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CGNX]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $407.07 was 25% above ZBRA's recorded price of $324.69 (16 analysts)
- **[medium] `options_skew_extreme`:** ZBRA 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** ZBRA sentiment reads bullish (0.50) while the share price fell 1.6% on Dec 22
<!-- STAGE5_END -->
