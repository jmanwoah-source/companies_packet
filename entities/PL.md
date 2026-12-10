---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -47.83
quant_composite_score: 26.08
market_cap: 3849403740.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 70.94
s5_dtc: 5.54
s5_pc_vol: 0.3
s5_em_5d_pct: 14.57
s5_div: 0.06
s5_wc_mat: 0.182
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 1db147053e4269e30f38024684a3be2ef366c74879306beabb5ebafea9e01551
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.83 / 26.08 |
| Market Cap | $3.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.31 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.202 / 0.645 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.0936 / 0.8001 / 1.367 |
| Primary 0.45d Spread / OI / DTE | 31.11% / 200 / 36 |
| 25d Skew Norm / 5d Delta | 0.0374 / 0.3410 |
| 25d Call Wing (Spread / OI) | 15.38% / 2112.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 220.0 |
| Risk Note |  | convexity_gate: spread 31.1% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 0, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: JEDI (2.99%), SHLD (0.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 70.94% | 5.54 | 0.3004 | 14.57% | 0.0596 | 0.182 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.23 was 147% above PL's recorded price of $11.82 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PL surged to 54% of volume, well above its 20-day avg of 21%
- **[medium] `options_skew_extreme`:** PL 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
