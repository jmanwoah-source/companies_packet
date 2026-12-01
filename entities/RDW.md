---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: WATCHLIST
net_score: -68.13
quant_composite_score: 15.94
market_cap: 1608908170.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.36
s5_sv_pct: 39.0
s5_dtc: 3.0
s5_pc_vol: 0.133
s5_em_5d_pct: 11.68
s5_div: 0.071
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/watchlist
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0243c510d5f8f3d0d67f4d969f0e52fb5d2808bb4e0d934b4540df43243c78f3
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -68.13 / 15.94 |
| Market Cap | $1.61B (Sweet Spot $2B-$80B: No) |
| Price | 6.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.966 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8134 / 1.4743 / 0.552 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 7495 / 45 |
| 25d Skew Norm / 5d Delta | 0.0215 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 4806.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 622.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.36 | 39.0% | 3.0 | 0.1328 | 11.68% | 0.0706 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 sits 72% above current price $6.73 for RDW (10 analysts)
- **[medium] `options_oi_wall_concentration`:** RDW has a large put open-interest wall at the $6.50 strike for 2026-12-11: 17,747 contracts, 15% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
