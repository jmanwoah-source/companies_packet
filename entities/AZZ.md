---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 50.21
quant_composite_score: 75.11
market_cap: 3911807644.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 45.82
s5_dtc: 3.26
s5_pc_vol: 0.0
s5_em_5d_pct: 5.78
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b47306ccd53782a1efe5dd6c8b76c5539264beb4c448ab7a4ce9cca377eb9baf
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 50.21 / 75.11 |
| Market Cap | $3.91B (Sweet Spot $2B-$80B: Yes) |
| Price | 130.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.544 / 0.075 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4804 / 0.3871 / 1.241 |
| Primary 0.45d Spread / OI / DTE | 34.59% / 5 / 36 |
| 25d Skew Norm / 5d Delta | -0.1203 / N/A |
| 25d Call Wing (Spread / OI) | 123.08% / 2.0 |
| 25d Put Wing (Spread / OI) | 88.24% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.6%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 27, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 45.82% | 3.26 | 0.0 | 5.78% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 25% above AZZ's recorded price of $129.70 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AZZ surged to 112% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AZZ surged to 64% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
