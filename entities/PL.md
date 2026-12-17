---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -49.51
quant_composite_score: 25.25
market_cap: 4033194900.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.31
s5_sv_pct: 49.25
s5_dtc: 5.54
s5_pc_vol: 0.699
s5_em_5d_pct: 10.58
s5_div: -0.013
s5_wc_mat: 0.299
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0bee8d7d90e77e85787726d840f489b2b7250d85a4198774ea6c14cde811cb00
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.51 / 25.25 |
| Market Cap | $4.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.431 / 0.893 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6922 / 0.7739 / 0.894 |
| Primary 0.45d Spread / OI / DTE | 55.56% / 57 / 43 |
| 25d Skew Norm / 5d Delta | 0.0420 / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 4.0 |
| 25d Put Wing (Spread / OI) | 133.33% / 2.0 |
| Risk Note |  | convexity_gate: spread 55.6%; OI 57 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: JEDI (3.19%), SHLD (0.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.31 | 49.25% | 5.54 | 0.6991 | 10.58% | -0.0128 | 0.299 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $25.54 was 116% above PL's recorded price of $11.80 (13 analysts)
- **[medium] `sentiment_price_divergence`:** PL sentiment reads bullish (0.58) while the share price fell 0.6% on Dec 14
- **[medium] `options_skew_extreme`:** PL 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
