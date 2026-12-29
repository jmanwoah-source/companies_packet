---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 73.37
quant_composite_score: 86.69
market_cap: 20770338177.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 50.39
s5_dtc: 7.73
s5_pc_vol: 0.641
s5_em_5d_pct: 8.04
s5_div: 0.564
s5_wc_mat: 0.619
s5_updated: "2026-12-29"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 096cd8c72c71d6b0838589191b56dfc291838b0a3fdc753c6609c3ce5aac6cdb
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.37 / 86.69 |
| Market Cap | $20.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.850 / 0.054 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6941 / 0.6128 / 1.133 |
| Primary 0.45d Spread / OI / DTE | 56.31% / 349 / 52 |
| 25d Skew Norm / 5d Delta | 0.1271 / 0.0953 |
| 25d Call Wing (Spread / OI) | 85.71% / 654.0 |
| 25d Put Wing (Spread / OI) | 7.59% / 815.0 |
| Risk Note |  | convexity_gate: spread 56.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.25%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 50.39% | 7.73 | 0.6413 | 8.04% | 0.564 | 0.619 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.78 was 67% above SYM's recorded price of $33.23 (16 analysts)
- **[high] `short_interest_spike`:** Short interest in SYM rose 52% to 24.13M shares (32.5% of float, ~7.7 days to cover)
- **[medium] `options_skew_extreme`:** SYM 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
