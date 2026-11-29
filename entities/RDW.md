---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: WATCHLIST
net_score: -70.76
quant_composite_score: 14.62
market_cap: 1608908170.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.63
s5_sv_pct: 42.19
s5_dtc: 3.0
s5_pc_vol: 1.201
s5_em_5d_pct: 11.89
s5_div: 0.086
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0b4a5396bd87d13064ea32a7ac8e2ff4dd6e5ce3d67224e5f0de99f115752d16
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -70.76 / 14.62 |
| Market Cap | $1.61B (Sweet Spot $2B-$80B: No) |
| Price | 6.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.216 / 0.966 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8037 / 1.4623 / 0.550 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 1371 / 48 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 7431.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 18.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.63 | 42.19% | 3.0 | 1.2014 | 11.89% | 0.0857 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 sits 80% above current price $6.43 for RDW (10 analysts)
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** RDW price up 9.2% with lower than average volume (8.22M vs 12.31M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
