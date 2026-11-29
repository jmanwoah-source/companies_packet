---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -16.87
quant_composite_score: 41.57
market_cap: 21470400000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.22
s5_sv_pct: 41.23
s5_dtc: 1.72
s5_pc_vol: 0.637
s5_em_5d_pct: 16.7
s5_div: 0.069
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fa3a785966cf5db9ca0d1bb689b07b7c31f694bf3346757df780f27d182cbefd
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.87 / 41.57 |
| Market Cap | $21.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 89.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.459 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1059 / 1.7466 / 0.633 |
| Primary 0.45d Spread / OI / DTE | 3.26% / 1963 / 48 |
| 25d Skew Norm / 5d Delta | 0.1246 / N/A |
| 25d Call Wing (Spread / OI) | 6.52% / 2351.0 |
| 25d Put Wing (Spread / OI) | 4.36% / 11990.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.61%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.22 | 41.23% | 1.72 | 0.6368 | 16.7% | 0.0689 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRWV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.60 sits 158% above current price $89.46 for NBIS (20 analysts)
- **[medium] `options_skew_extreme`:** NBIS 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NBIS price up 5.3% with lower than average volume (20.24M vs 36.99M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
