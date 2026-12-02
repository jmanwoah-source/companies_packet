---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: WATCHLIST
net_score: -65.07
quant_composite_score: 17.47
market_cap: 1608908170.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 39.46
s5_dtc: 3.0
s5_pc_vol: 0.211
s5_em_5d_pct: 11.2
s5_div: -0.022
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 51efdd70c104328b6d31269232bda4d0b74a2d91f5dc59b113618a7af88104bc
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -65.07 / 17.47 |
| Market Cap | $1.61B (Sweet Spot $2B-$80B: No) |
| Price | 6.43 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.180 / 0.840 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 39.46% | 3.0 | 0.2108 | 11.2% | -0.0222 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 sits 64% above current price $7.06 for RDW (10 analysts)
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_oi_wall_concentration`:** RDW has a large put open-interest wall at the $6.50 strike for 2026-12-11: 17,747 contracts, 15% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
