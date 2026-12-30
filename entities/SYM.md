---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 67.45
quant_composite_score: 83.73
market_cap: 20770338177.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.52
s5_sv_pct: 41.02
s5_dtc: 7.73
s5_pc_vol: 0.2
s5_em_5d_pct: 8.25
s5_div: 0.957
s5_wc_mat: 0.619
s5_updated: "2026-12-30"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 112ab4d00e9685608405af4cfd2667dec9baa89df22de78877940a03bce96a90
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.45 / 83.73 |
| Market Cap | $20.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.696 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6848 / 0.5943 / 1.152 |
| Primary 0.45d Spread / OI / DTE | 29.21% / 417 / 51 |
| 25d Skew Norm / 5d Delta | -0.0143 / -0.0461 |
| 25d Call Wing (Spread / OI) | 9.52% / 665.0 |
| 25d Put Wing (Spread / OI) | 33.33% / 573.0 |
| Risk Note |  | convexity_gate: spread 29.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.52 | 41.02% | 7.73 | 0.2004 | 8.25% | 0.9571 | 0.619 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.78 was 70% above SYM's recorded price of $32.71 (16 analysts)
- **[high] `short_interest_spike`:** Short interest in SYM rose 52% to 24.13M shares (32.5% of float, ~7.7 days to cover)
- **[medium] `options_pc_ratio_extreme`:** SYM put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
