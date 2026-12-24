---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 49.94
quant_composite_score: 74.97
market_cap: 3790321076.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.63
s5_sv_pct: 45.15
s5_dtc: 3.26
s5_pc_vol: null
s5_em_5d_pct: 5.98
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d5f853b01f49e4191f10896d387b7e48a9c35ff80f121477e6352ef811571f86
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.94 / 74.97 |
| Market Cap | $3.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 126.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.581 / 0.115 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3667 / 0.3172 / 1.156 |
| Primary 0.45d Spread / OI / DTE | 54.24% / 209 / 57 |
| 25d Skew Norm / 5d Delta | 0.1533 / 0.0889 |
| 25d Call Wing (Spread / OI) | 98.04% / 19.0 |
| 25d Put Wing (Spread / OI) | 106.25% / 3.0 |
| Risk Note |  | convexity_gate: spread 54.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 13, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.63 | 45.15% | 3.26 | None | 5.98% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 was 28% above AZZ's recorded price of $126.67 (10 analysts)
- **[medium] `options_skew_extreme`:** AZZ 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** AZZ shows unusual volume drop: 82.50K vs 210.67K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
