---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 69.82
quant_composite_score: 84.91
market_cap: 55456240000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.66
s5_sv_pct: 33.7
s5_dtc: 2.14
s5_pc_vol: 0.652
s5_em_5d_pct: 9.07
s5_div: -0.004
s5_wc_mat: 0.401
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: dbf2cabe15b6243a2cdffbc169bf46e1276c6b543ec2e6b00c403de812887fa2
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.82 / 84.91 |
| Market Cap | $55.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.14 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.941 / 0.206 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6561 / 1.1116 / 0.590 |
| Primary 0.45d Spread / OI / DTE | 14.13% / 1315 / 31 |
| 25d Skew Norm / 5d Delta | 0.0680 / 0.0012 |
| 25d Call Wing (Spread / OI) | 17.98% / 9724.0 |
| 25d Put Wing (Spread / OI) | 23.08% / 1612.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.24%), QTUM (1.37%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.66 | 33.7% | 2.14 | 0.6524 | 9.07% | -0.0041 | 0.401 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ANET]], [[DELL]], [[SMCI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.39 was 55% above HPE's recorded price of $41.45 (21 analysts)
- **[medium] `sentiment_price_divergence`:** HPE sentiment reads bullish (0.38) while the share price fell 1.6% on Dec 14
- **[medium] `sec_filing_risk_change`:** HPE made notable revisions to the Risk Factors section in its new 10-K (filed 2026-12-14) vs the prior 10-K; change score 0.40 on a 0 to 1 scale

### SEC Item 1A Risk Diff (10-K 2026-12-14, mat=0.401)
- [MODIFIED] •System security risks, data protection incidents, cyberattacks, systems integration issues, or other events could disrupt our internal operations or IT services provided to customers, and any such di
- [MODIFIED] •Any failure by us to identify, manage, and complete acquisitions and subsequent integrations, divestitures, and other significant transactions successfully could harm our financial results, business,
<!-- STAGE5_END -->
