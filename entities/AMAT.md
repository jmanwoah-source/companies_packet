---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.29
quant_composite_score: 84.64
market_cap: 258382637280.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.87
s5_sv_pct: 35.34
s5_dtc: 2.55
s5_pc_vol: 0.803
s5_em_5d_pct: 8.11
s5_div: 0.066
s5_wc_mat: 0.707
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7de71bf5627cdf9d176913e73281041729df6ee6678dd32a6addd714ac0552ca
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.29 / 84.64 |
| Market Cap | $258.38B (Sweet Spot $2B-$80B: No) |
| Price | 328.26 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.886 / 0.161 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6118 / 0.7575 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 9.92% / 793 / 58 |
| 25d Skew Norm / 5d Delta | 0.0636 / -0.0433 |
| 25d Call Wing (Spread / OI) | 11.11% / 857.0 |
| 25d Put Wing (Spread / OI) | 17.32% / 504.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.86%), QTUM (0.88%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.87 | 35.34% | 2.55 | 0.8031 | 8.11% | 0.0661 | 0.707 |

### PRO Anomalies
- **[medium] `trending_stock_bearish`:** AMAT is trending bearish with a -1.8% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $539.69 was 79% above AMAT's recorded price of $299.95 (35 analysts)
- **[medium] `short_interest_spike`:** Short interest in AMAT rose 31% to 21.93M shares (2.8% of float, ~2.6 days to cover)

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.707)
- [MODIFIED] The industries in which we operate, including the global semiconductor industry, have historically been cyclical and are subject to volatility in customer demand. Demand for our products and services 
- [MODIFIED] Our business and the industries we serve are subject to uncertain and adverse economic and business conditions, including volatility in financial markets, national debt, fiscal or monetary concerns, i

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
