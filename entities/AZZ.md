---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 86.81
quant_composite_score: 93.41
market_cap: 3911807644.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 60.77
s5_dtc: 3.29
s5_pc_vol: null
s5_em_5d_pct: 5.98
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8ca00b2a0af20d5830aac32df1a848ddb4c2e81eb6a0a1087d1e5a7f3d1127cb
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 86.81 / 93.41 |
| Market Cap | $3.91B (Sweet Spot $2B-$80B: Yes) |
| Price | 130.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.204 / 0.077 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4401 / 0.4350 / 1.012 |
| Primary 0.45d Spread / OI / DTE | 36.80% / 1 / 39 |
| 25d Skew Norm / 5d Delta | 0.1279 / -0.0597 |
| 25d Call Wing (Spread / OI) | 102.70% / 2.0 |
| 25d Put Wing (Spread / OI) | 101.75% / 0.0 |
| Risk Note |  | convexity_gate: spread 36.8%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 30, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 60.77% | 3.29 | None | 5.98% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AZZ sentiment reads bullish (0.33) while the share price fell 2.5% on Dec 4
- **[medium] `sentiment_price_divergence`:** AZZ sentiment reads bearish (-0.50) while the share price rose 1.0% on Dec 2
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 sits 27% above current price $127.74 for AZZ (10 analysts)
<!-- STAGE5_END -->
