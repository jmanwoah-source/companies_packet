---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -36.13
quant_composite_score: 31.94
market_cap: 4319177700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.6
s5_sv_pct: 44.68
s5_dtc: 2.98
s5_pc_vol: 1.768
s5_em_5d_pct: 10.38
s5_div: 0.159
s5_wc_mat: 0.299
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: e648b65e61a663040f069aab060aab22cbfb6e67f879deb5b054775ff136e612
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -36.13 / 31.94 |
| Market Cap | $4.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.681 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7600 / 0.7388 / 1.029 |
| Primary 0.45d Spread / OI / DTE | 32.26% / 572 / 50 |
| 25d Skew Norm / 5d Delta | -0.0912 / N/A |
| 25d Call Wing (Spread / OI) | 100.00% / 694.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 4721.0 |
| Risk Note |  | convexity_gate: spread 32.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (3.14%), SHLD (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.6 | 44.68% | 2.98 | 1.7681 | 10.38% | 0.1593 | 0.299 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.42 was 101% above PL's recorded price of $11.64 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** PL put/call volume ratio reached the 99th percentile of its 1-year range (1.77): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** PL 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
