---
ticker: ACLS
name: "Axcelis Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -55.56
quant_composite_score: 22.22
market_cap: 3181021100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 80.73
s5_dtc: 2.59
s5_pc_vol: 1.268
s5_em_5d_pct: 9.83
s5_div: 0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 88e5650ce2857348f51c9f3b2eb7839f720b22fc848955eaeb1ab42e0316092d
---

# Axcelis Technologies, Inc. (ACLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.56 / 22.22 |
| Market Cap | $3.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 103.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.319 / 0.851 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6420 / 0.8799 / 0.730 |
| Primary 0.45d Spread / OI / DTE | 31.71% / 6 / 45 |
| 25d Skew Norm / 5d Delta | 0.1045 / N/A |
| 25d Call Wing (Spread / OI) | 45.71% / 82.0 |
| 25d Put Wing (Spread / OI) | 56.21% / 0.0 |
| Risk Note |  | convexity_gate: spread 31.7%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AEHR]], [[AMAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 80.73% | 2.59 | 1.2676 | 9.83% | 0.1794 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ACLS sentiment reads bearish (-1.00) while the share price rose 3.6% on Nov 30
- **[medium] `analyst_target_divergence`:** Analyst mean target $132.00 sits 28% above current price $103.00 for ACLS (3 analysts)
- **[medium] `price_sentiment_divergence`:** ACLS price up 6.3% with lower than average volume (254.89K vs 365.04K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
