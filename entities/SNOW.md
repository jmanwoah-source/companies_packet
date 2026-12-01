---
ticker: SNOW
name: "Snowflake Inc."
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -67.46
quant_composite_score: 16.27
market_cap: 97475112000.0
execution_sweet_spot: false
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 51.03
s5_dtc: 3.66
s5_pc_vol: 0.291
s5_em_5d_pct: 11.41
s5_div: -0.007
s5_wc_mat: 0.154
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/watchlist
- gate/note_earnings
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: bbd2a20497c5aba0dbcad48199cc92141a68ae9312c8ea1c69c25076c999de93
---

# Snowflake Inc. (SNOW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -67.46 / 16.27 |
| Market Cap | $97.48B (Sweet Spot $2B-$80B: No) |
| Price | 276.29 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.188 / 0.884 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6724 / 0.6309 / 1.066 |
| Primary 0.45d Spread / OI / DTE | 9.64% / 936 / 46 |
| 25d Skew Norm / 5d Delta | 0.0872 / 0.0453 |
| 25d Call Wing (Spread / OI) | 10.29% / 2387.0 |
| 25d Put Wing (Spread / OI) | 10.17% / 2967.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-02 (days: 2, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: QTUM (1.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ESTC]], [[MDB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 51.03% | 3.66 | 0.2909 | 11.41% | -0.0072 | 0.154 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $428.55 sits 55% above current price $276.29 for SNOW (47 analysts)
- **[medium] `options_pc_ratio_extreme`:** SNOW put/call volume ratio fell to the 2nd percentile of its 1-year range (0.29): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** SNOW 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
