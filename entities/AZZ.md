---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 72.39
quant_composite_score: 86.19
market_cap: 3790321076.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.46
s5_sv_pct: 56.05
s5_dtc: 3.26
s5_pc_vol: 6.0
s5_em_5d_pct: 6.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 11e99f61347407309cff6e3f916e982d368743195c72b64f62f75741498ce67c
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.39 / 86.19 |
| Market Cap | $3.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.824 / 0.046 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4178 / 0.4380 / 0.954 |
| Primary 0.45d Spread / OI / DTE | 56.18% / 2 / 28 |
| 25d Skew Norm / 5d Delta | 0.0644 / N/A |
| 25d Call Wing (Spread / OI) | 160.78% / 6.0 |
| 25d Put Wing (Spread / OI) | 93.33% / 0.0 |
| Risk Note |  | convexity_gate: spread 56.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 18, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.46 | 56.05% | 3.26 | 6.0 | 6.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 29% above AZZ's recorded price of $125.52 (10 analysts)
- **[medium] `price_sentiment_divergence`:** AZZ price up 2.1% with lower than average volume (127.07K vs 174.41K average, 0.7x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** AZZ experiencing significant mention volume spike: 9 mentions (2.0σ above its recent baseline)
<!-- STAGE5_END -->
