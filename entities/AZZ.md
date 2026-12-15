---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 72.36
quant_composite_score: 86.18
market_cap: 3696961940.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 39.62
s5_dtc: 3.26
s5_pc_vol: null
s5_em_5d_pct: 6.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 62197fbbfbed2ab75025cf4096f51a83513417e84e61e8b66e5979abfbec44d2
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.36 / 86.18 |
| Market Cap | $3.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 123.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.899 / 0.121 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4712 / 0.4239 / 1.112 |
| Primary 0.45d Spread / OI / DTE | 53.06% / 5 / 31 |
| 25d Skew Norm / 5d Delta | 0.0363 / 0.1566 |
| 25d Call Wing (Spread / OI) | 141.46% / 6.0 |
| 25d Put Wing (Spread / OI) | 125.00% / 1.0 |
| Risk Note |  | convexity_gate: spread 53.1%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 22, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 13942 chars / No |
| Primary Risk | No material red flags detected in transcript or 10-K. Strong organic growth and steady backlog support bullish thesis. |
| Tribunal Summary | Transcript shows strong Q2 execution (+16.7% sales) and steady backlog with no churn. Acquisition impact minimal (1 month). Winter risk noted but managed. No dilution or margin compression evident. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 39.62% | 3.26 | None | 6.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 31% above AZZ's recorded price of $123.67 (10 analysts)
- **[medium] `options_skew_extreme`:** AZZ 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** AZZ price down 5.2% with lower than average volume (143.33K vs 208.43K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
