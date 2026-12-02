---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -56.11
quant_composite_score: 21.95
market_cap: 3811964800.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.39
s5_sv_pct: 64.19
s5_dtc: 4.55
s5_pc_vol: 0.321
s5_em_5d_pct: 13.47
s5_div: -0.103
s5_wc_mat: 0.182
s5_updated: "2026-12-02"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 86dcf571f8f0f25a051f9bcf3d07f11dc2dc340842e8ca106081d4552b1add8d
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.11 / 21.95 |
| Market Cap | $3.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.20 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.275 / 0.814 |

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

- Earnings: 2026-12-10 (days: 8, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (3.01%), SHLD (0.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.39 | 64.19% | 4.55 | 0.3206 | 13.47% | -0.1032 | 0.182 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.23 sits 142% above current price $12.06 for PL (12 analysts)
- **[high] `options_iv_rank_spike`:** PL implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 151%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `options_skew_extreme`:** PL 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
