---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 65.12
quant_composite_score: 82.56
market_cap: 234186322560.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.86
s5_sv_pct: 26.03
s5_dtc: 3.64
s5_pc_vol: 1.103
s5_em_5d_pct: 7.56
s5_div: 0.127
s5_wc_mat: 0.707
s5_updated: "2026-12-25"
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
wiki_state_hash: ecca51cc3487e6c2615272560c6aefcbf324d173d66be6ce55fa9936ff848dbe
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.12 / 82.56 |
| Market Cap | $234.19B (Sweet Spot $2B-$80B: No) |
| Price | 297.52 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.785 / 0.125 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5998 / 0.7227 / 0.830 |
| Primary 0.45d Spread / OI / DTE | 8.56% / 802 / 57 |
| 25d Skew Norm / 5d Delta | 0.0885 / -0.0184 |
| 25d Call Wing (Spread / OI) | 12.03% / 1069.0 |
| 25d Put Wing (Spread / OI) | 9.41% / 531.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.01%), QTUM (1.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.86 | 26.03% | 3.64 | 1.1027 | 7.56% | 0.1273 | 0.707 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $539.69 was 81% above AMAT's recorded price of $297.52 (35 analysts)
- **[medium] `short_interest_spike`:** Short interest in AMAT rose 31% to 21.93M shares (2.8% of float, ~2.6 days to cover)
- **[medium] `volume_drop_anomaly`:** AMAT shows unusual volume drop: 2.47M vs 7.20M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.707)
- [MODIFIED] The industries in which we operate, including the global semiconductor industry, have historically been cyclical and are subject to volatility in customer demand. Demand for our products and services 
- [MODIFIED] Our business and the industries we serve are subject to uncertain and adverse economic and business conditions, including volatility in financial markets, national debt, fiscal or monetary concerns, i

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
