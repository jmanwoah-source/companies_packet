---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -6.59
quant_composite_score: 46.7
market_cap: 2923938990.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.62
s5_sv_pct: 60.16
s5_dtc: 3.53
s5_pc_vol: 0.353
s5_em_5d_pct: 13.26
s5_div: 0.218
s5_wc_mat: 0.752
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 65e9cafc417bfbf28d1ccdc957c34a88dcfd28e35a14d68293309e0653e757f9
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -6.59 / 46.70 |
| Market Cap | $2.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.53 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.497 / 0.553 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8832 / 1.3141 / 0.672 |
| Primary 0.45d Spread / OI / DTE | 8.60% / 765 / 48 |
| 25d Skew Norm / 5d Delta | 0.1445 / N/A |
| 25d Call Wing (Spread / OI) | 17.39% / 7791.0 |
| 25d Put Wing (Spread / OI) | 8.16% / 4605.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-10 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.69%), QTUM (0.61%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.62 | 60.16% | 3.53 | 0.3533 | 13.26% | 0.218 | 0.752 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 sits 122% above current price $8.53 for RGTI (13 analysts)
- **[medium] `options_skew_extreme`:** RGTI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** RGTI price up 8.7% with lower than average volume (13.83M vs 19.66M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
