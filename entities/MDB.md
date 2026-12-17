---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 71.87
quant_composite_score: 85.94
market_cap: 20310798915.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.21
s5_sv_pct: 47.67
s5_dtc: 2.34
s5_pc_vol: 0.247
s5_em_5d_pct: 8.39
s5_div: -0.298
s5_wc_mat: 0.567
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6054dfc7c3ea81826db5cacfe79d366d8045d11624df30932597328986a9ea11
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.87 / 85.94 |
| Market Cap | $20.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.825 / 0.056 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5414 / 0.9313 / 0.581 |
| Primary 0.45d Spread / OI / DTE | 62.24% / 8 / 43 |
| 25d Skew Norm / 5d Delta | 0.0881 / -0.0283 |
| 25d Call Wing (Spread / OI) | 84.32% / 0.0 |
| 25d Put Wing (Spread / OI) | 69.46% / 15.0 |
| Risk Note |  | convexity_gate: spread 62.2%; OI 8 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.06%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.21 | 47.67% | 2.34 | 0.2472 | 8.39% | -0.2976 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $406.84 was 56% above MDB's recorded price of $259.25 (37 analysts)
- **[medium] `options_pc_ratio_extreme`:** MDB put/call volume ratio fell to the 2nd percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** MDB shows unusual volume drop: 1.27M vs 2.61M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
