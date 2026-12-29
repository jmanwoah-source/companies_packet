---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -37.52
quant_composite_score: 31.24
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
s5_d30: 1.33
s5_sv_pct: 48.18
s5_dtc: 2.98
s5_pc_vol: 0.235
s5_em_5d_pct: 10.03
s5_div: 0.068
s5_wc_mat: 0.299
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5aa28141eb652afea156ede508a37582cc8887a22858c3f265d5c0b3c4712f6e
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -37.52 / 31.24 |
| Market Cap | $4.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.373 / 0.709 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7675 / 0.7554 / 1.016 |
| Primary 0.45d Spread / OI / DTE | 25.64% / 516 / 52 |
| 25d Skew Norm / 5d Delta | -0.1515 / -0.1544 |
| 25d Call Wing (Spread / OI) | 80.00% / 429.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 3376.0 |
| Risk Note |  | convexity_gate: spread 25.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -19, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (3.14%), SHLD (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.33 | 48.18% | 2.98 | 0.2353 | 10.03% | 0.068 | 0.299 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.42 was 93% above PL's recorded price of $12.13 (12 analysts)
- **[medium] `price_sentiment_divergence`:** PL price down 3.5% with lower than average volume (8.37M vs 15.71M average, 0.5x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** PL put/call volume ratio reached the 96th percentile of its 1-year range (1.25): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
