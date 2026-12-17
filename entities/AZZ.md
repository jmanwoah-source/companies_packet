---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 62.05
quant_composite_score: 81.02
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
s5_d30: -18.64
s5_sv_pct: 44.24
s5_dtc: 3.26
s5_pc_vol: 0.0
s5_em_5d_pct: 6.53
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f1f6e224f8b281f9be370132163f701edf6ac8a8771111e1d1bc555a9ab45a28
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.05 / 81.02 |
| Market Cap | $3.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 123.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.745 / 0.128 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4286 / 0.4306 / 0.995 |
| Primary 0.45d Spread / OI / DTE | 77.46% / 2 / 29 |
| 25d Skew Norm / 5d Delta | 0.1377 / 0.1348 |
| 25d Call Wing (Spread / OI) | 166.67% / 2.0 |
| 25d Put Wing (Spread / OI) | 94.34% / 0.0 |
| Risk Note |  | convexity_gate: spread 77.5%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 20, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 44.24% | 3.26 | 0.0 | 6.53% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 32% above AZZ's recorded price of $122.90 (10 analysts)
- **[medium] `mention_anomaly`:** AZZ experiencing significant mention volume spike: 9 mentions (2.0σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** AZZ price down 2.6% with significantly lower volume (0 vs 178.28K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
