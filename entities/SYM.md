---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 84.77
quant_composite_score: 92.39
market_cap: 19191377923.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 48.69
s5_dtc: 6.14
s5_pc_vol: 0.45
s5_em_5d_pct: 9.07
s5_div: 0.414
s5_wc_mat: 0.619
s5_updated: "2026-12-14"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a135eb3c556dc4691a0ce34a76fb5511ae29298b047b8b7d6d35c6107ab0d19b
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.77 / 92.39 |
| Market Cap | $19.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.061 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6512 / 0.7946 / 0.820 |
| Primary 0.45d Spread / OI / DTE | 74.63% / 171 / 32 |
| 25d Skew Norm / 5d Delta | 0.0299 / -0.0106 |
| 25d Call Wing (Spread / OI) | 42.42% / 362.0 |
| 25d Put Wing (Spread / OI) | 62.86% / 612.0 |
| Risk Note |  | convexity_gate: spread 74.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 48.69% | 6.14 | 0.4498 | 9.07% | 0.4142 | 0.619 |

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** SYM shows unusual volume spike: 8.51M vs 3.20M average (2.7x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.59 was 79% above SYM's recorded price of $31.48 (16 analysts)
- **[medium] `analyst_called_it`:** SYM fell 21.2% over the 5 sessions to Dec 10. Robert Jamieson at Needham cut its price target to $60 on Sep 15, 79 days before the move began. Of the 5 firms that published a price target on SYM in the 90 days before the move, 2 had revised downward, 1 had revised upward and 2 left targets unchanged.

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
