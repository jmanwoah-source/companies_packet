---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 85.47
quant_composite_score: 92.73
market_cap: 20939573846.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 15.81
s5_sv_pct: 44.06
s5_dtc: 2.29
s5_pc_vol: 0.729
s5_em_5d_pct: 9.07
s5_div: 0.002
s5_wc_mat: 0.567
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
wiki_state_hash: 47f4684a62c1ce057981605c9b7425e2d75de7289c8aeb287fc10bc43ee478fc
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 85.47 / 92.73 |
| Market Cap | $20.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 260.09 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 1.133 / 0.051 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5787 / 0.9553 / 0.606 |
| Primary 0.45d Spread / OI / DTE | 8.20% / 426 / 38 |
| 25d Skew Norm / 5d Delta | 0.0572 / 0.0142 |
| 25d Call Wing (Spread / OI) | 6.52% / 803.0 |
| 25d Put Wing (Spread / OI) | 11.48% / 717.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (0.98%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.81 | 44.06% | 2.29 | 0.7291 | 9.07% | 0.0018 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** MDB fell 21.6% over the 5 sessions to Dec 7. Karl Keirstead at UBS cut its price target to $410 on Sep 2, 89 days before the move began. Of the 13 firms that published a price target on MDB in the 90 days before the move, 4 had revised downward, 8 had revised upward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $413.70 was 60% above MDB's recorded price of $257.13 (36 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MDB surged to 157% of volume, well above its 20-day avg of 17%

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
