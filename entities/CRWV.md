---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -88.65
quant_composite_score: 5.67
market_cap: 24552949876.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 30.73
s5_sv_pct: 54.02
s5_dtc: 1.15
s5_pc_vol: 0.709
s5_em_5d_pct: 15.81
s5_div: 0.028
s5_wc_mat: 0.704
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 909cf6cc424780baf0246de2982cf99f870c6897c540ee32eb8460e64572303c
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -88.65 / 5.67 |
| Market Cap | $24.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.011 / 1.205 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0499 / 1.5861 / 0.662 |
| Primary 0.45d Spread / OI / DTE | 4.26% / 6488 / 48 |
| 25d Skew Norm / 5d Delta | 0.1553 / N/A |
| 25d Call Wing (Spread / OI) | 4.16% / 25973.0 |
| 25d Put Wing (Spread / OI) | 3.77% / 4361.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-10 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 75% / -10.0 |
| 10-K Corpus / Degraded | 13949 chars / No |
| Primary Risk | Massive $133B backlog and sold-out capacity through 2027 create a fundamental floor. High growth offsets distress metrics, making a 20-30% drop unlikely despite low AltmanZ. |
| Tribunal Summary | Despite AltmanZ 0.03 indicating distress, the company has $133B backlog, 168% YoY revenue growth, and is sold out through 2027. The PUT thesis is invalidated by overwhelming demand and pricing power, creating a severe bear-trap risk for short sellers. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 30.73 | 54.02% | 1.15 | 0.7089 | 15.81% | 0.0276 | 0.704 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $114.45 sits 159% above current price $44.15 for CRWV (38 analysts)
- **[medium] `sentiment_price_divergence`:** CRWV sentiment reads bearish (-0.10) while the share price rose 3.7% on Nov 27
- **[medium] `options_skew_extreme`:** CRWV 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prepares $4.5B GPU-Backed Loan Tied to Meta Contract *(sent=-0.05263157894736842)*
- CoreWeave Shares Hit 52-Week Low Near $40 as AI Infrastructure Selloff Deepens *(sent=-0.5789473684210527)*
<!-- STAGE5_END -->
