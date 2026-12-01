---
ticker: MRVL
name: "Marvell Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 52.86
quant_composite_score: 76.43
market_cap: 123080213088.0
execution_sweet_spot: false
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.09
s5_sv_pct: 29.45
s5_dtc: 1.0
s5_pc_vol: 0.547
s5_em_5d_pct: 12.99
s5_div: 0.009
s5_wc_mat: 0.17
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_earnings
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ccde593155b96ad056c17deee6e9a8edd76382c787a40cc5b7d3b419532849cf
---

# Marvell Technology, Inc. (MRVL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 52.86 / 76.43 |
| Market Cap | $123.08B (Sweet Spot $2B-$80B: No) |
| Price | 140.54 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.737 / 0.237 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7539 / 1.4254 / 0.529 |
| Primary 0.45d Spread / OI / DTE | 2.15% / 2609 / 46 |
| 25d Skew Norm / 5d Delta | 0.0706 / N/A |
| 25d Call Wing (Spread / OI) | 4.12% / 3718.0 |
| 25d Put Wing (Spread / OI) | 3.66% / 4846.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: SMH (3.19%), XSD (1.83%), DTCR (1.57%), QTUM (0.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CBRS]], [[CRDO]], [[LITE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.09 | 29.45% | 1.0 | 0.5471 | 12.99% | 0.0095 | 0.17 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CBRS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $292.58 sits 108% above current price $140.54 for MRVL (39 analysts)
- **[medium] `short_interest_spike`:** Short interest in MRVL rose 25% to 32.73M shares (3.7% of float, ~1.0 days to cover)
- **[medium] `options_skew_extreme`:** MRVL 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
