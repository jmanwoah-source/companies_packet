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
s5_action: "VETO_SQUEEZE"
s5_d30: 34.04
s5_sv_pct: 45.64
s5_dtc: 3.0
s5_pc_vol: 1.61
s5_em_5d_pct: 11.62
s5_div: 0.037
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a3614df43570363dafaf1a5461fc4756da6fdf119484a7909c1403a1726e0c3e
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
| IV 45d / RV 20d / Vol Ratio | 0.8246 / 1.4612 / 0.564 |
| Primary 0.45d Spread / OI / DTE | 46.15% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0634 / N/A |
| 25d Call Wing (Spread / OI) | 120.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 52.63% / 0.0 |
| Risk Note |  | convexity_gate: spread 46.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.04 | 45.64% | 3.0 | 1.6097 | 11.62% | 0.0367 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** RDW rose 20.3% over the 5 sessions to Dec 2. Mike Crawford at B.Riley Financial raised its price target to $15 on Nov 2, 22 days before the move began. Of the 3 firms that published a price target on RDW in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 sat 63% above RDW's price of $7.10 when this signal was computed (10 analysts)
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
