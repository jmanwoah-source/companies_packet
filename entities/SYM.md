---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 80.09
quant_composite_score: 90.05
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
s5_d30: 0.0
s5_sv_pct: 48.29
s5_dtc: 7.73
s5_pc_vol: 0.856
s5_em_5d_pct: 7.22
s5_div: 0.589
s5_wc_mat: 0.619
s5_updated: "2026-12-28"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: b9b2ac79e3aa29a0cb944f22196b969bf17a0265656ba2c576d1568b0cc9cec9
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.09 / 90.05 |
| Market Cap | $20.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.936 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6659 / 0.6156 / 1.082 |
| Primary 0.45d Spread / OI / DTE | 37.04% / 350 / 53 |
| 25d Skew Norm / 5d Delta | 0.0036 / -0.0036 |
| 25d Call Wing (Spread / OI) | 56.00% / 644.0 |
| 25d Put Wing (Spread / OI) | 31.88% / 812.0 |
| Risk Note |  | convexity_gate: spread 37.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 48.29% | 7.73 | 0.8558 | 7.22% | 0.5892 | 0.619 |

### PRO Anomalies
- **[high] `short_interest_spike`:** Short interest in SYM rose 52% to 24.13M shares (32.5% of float, ~7.7 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.78 was 63% above SYM's recorded price of $34.07 (16 analysts)
- **[high] `volume_drop_anomaly`:** SYM shows unusual volume drop: 862.88K vs 3.37M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
