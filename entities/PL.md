---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -41.97
quant_composite_score: 29.01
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
s5_d30: 1.22
s5_sv_pct: 34.4
s5_dtc: 2.98
s5_pc_vol: 1.251
s5_em_5d_pct: 9.07
s5_div: 0.151
s5_wc_mat: 0.299
s5_updated: "2026-12-28"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d7515b81c59b187235913e094e06b89896302c470a6985b083cfbe7d5081f9a4
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -41.97 / 29.01 |
| Market Cap | $4.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.329 / 0.709 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7418 / 0.7601 / 0.976 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 517 / 53 |
| 25d Skew Norm / 5d Delta | -0.0514 / 0.0006 |
| 25d Call Wing (Spread / OI) | 31.58% / 424.0 |
| 25d Put Wing (Spread / OI) | 37.04% / 315.0 |
| Risk Note |  | convexity_gate: spread 28.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (3.14%), SHLD (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 34.4% | 2.98 | 1.2511 | 9.07% | 0.1509 | 0.299 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PL put/call volume ratio reached the 96th percentile of its 1-year range (1.25): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $25.46 was 102% above PL's recorded price of $12.57 (13 analysts)
- **[medium] `options_pc_ratio_extreme`:** PL put/call volume ratio reached the 96th percentile of its 1-year range (1.25): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
