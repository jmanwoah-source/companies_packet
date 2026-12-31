---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 60.16
quant_composite_score: 80.08
market_cap: 3772965852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 52.6
s5_dtc: 4.5
s5_pc_vol: 2.0
s5_em_5d_pct: 6.53
s5_div: -0.064
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 75a045487b479d3dad372a783a90f09f624a168523185b8e3034352668512018
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.16 / 80.08 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.659 / 0.068 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3638 / 0.2940 / 1.237 |
| Primary 0.45d Spread / OI / DTE | 48.65% / 1 / 50 |
| 25d Skew Norm / 5d Delta | 0.2075 / N/A |
| 25d Call Wing (Spread / OI) | 139.13% / 2.0 |
| 25d Put Wing (Spread / OI) | 84.11% / 2.0 |
| Risk Note |  | convexity_gate: spread 48.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 6, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-21 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14003 chars / No |
| Primary Risk | No explicit thesis-breaking red flags. Strong earnings beat and raised guidance support bullish setup. |
| Tribunal Summary | Strong Q2 results (+16.7% sales) and raised guidance support CALL thesis. Risks include winter seasonality and substrate lead times, but backlog remains steady. No dilution or churn detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 52.6% | 4.5 | 2.0 | 6.53% | -0.0636 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 31% above AZZ's recorded price of $123.68 (10 analysts)
- **[medium] `options_skew_extreme`:** AZZ 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `earnings_upcoming`:** AZZ Inc. (AZZ) reports earnings on 2027-01-06 (after close). Estimated EPS: $1.88 (Q3 2027)
<!-- STAGE5_END -->
