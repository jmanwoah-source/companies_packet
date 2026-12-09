---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 89.62
quant_composite_score: 94.81
market_cap: 20939573846.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -39.39
s5_sv_pct: 48.33
s5_dtc: 2.29
s5_pc_vol: 0.46
s5_em_5d_pct: 8.94
s5_div: 0.022
s5_wc_mat: 0.567
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 3d7c5b4f34ccf0e23c15d65be4c01127019421917891e83555dc9ed80da5e3d7
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 89.62 / 94.81 |
| Market Cap | $20.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 260.09 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.284 / 0.049 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5608 / 0.9543 / 0.588 |
| Primary 0.45d Spread / OI / DTE | 17.60% / 614 / 37 |
| 25d Skew Norm / 5d Delta | 0.0993 / -0.0316 |
| 25d Call Wing (Spread / OI) | 52.55% / 902.0 |
| 25d Put Wing (Spread / OI) | 10.03% / 717.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -8, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -39.39 | 48.33% | 2.29 | 0.4604 | 8.94% | 0.0221 | 0.567 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $410.89 was 52% above MDB's recorded price of $268.58 (37 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MDB surged to 86% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** MDB price up 4.5% with lower than average volume (1.57M vs 2.34M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
