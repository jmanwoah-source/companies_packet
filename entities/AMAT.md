---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.45
quant_composite_score: 76.22
market_cap: 245912039662.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.78
s5_sv_pct: 14.37
s5_dtc: 2.55
s5_pc_vol: 1.337
s5_em_5d_pct: 9.76
s5_div: -0.1
s5_wc_mat: 0.707
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: f1a198e748035b4f914d9890b3097de5eabd6c61ede887912579c6d4d23ed705
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.45 / 76.22 |
| Market Cap | $245.91B (Sweet Spot $2B-$80B: No) |
| Price | 309.87 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.665 / 0.170 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7145 / 0.9347 / 0.764 |
| Primary 0.45d Spread / OI / DTE | 7.94% / 1316 / 31 |
| 25d Skew Norm / 5d Delta | 0.1038 / -0.0101 |
| 25d Call Wing (Spread / OI) | 2.82% / 1508.0 |
| 25d Put Wing (Spread / OI) | 2.27% / 1154.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.97%), QTUM (0.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.78 | 14.37% | 2.55 | 1.3375 | 9.76% | -0.0997 | 0.707 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $549.54 was 84% above AMAT's recorded price of $297.27 (35 analysts)
- **[medium] `short_interest_spike`:** Short interest in AMAT rose 31% to 21.93M shares (2.8% of float, ~2.6 days to cover)
- **[medium] `sentiment_price_divergence`:** AMAT sentiment reads bullish (0.44) while the share price fell 4.1% on Dec 14

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.707)
- [MODIFIED] The industries in which we operate, including the global semiconductor industry, have historically been cyclical and are subject to volatility in customer demand. Demand for our products and services 
- [MODIFIED] Our business and the industries we serve are subject to uncertain and adverse economic and business conditions, including volatility in financial markets, national debt, fiscal or monetary concerns, i

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
