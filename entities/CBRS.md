---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -88.56
quant_composite_score: 5.72
market_cap: 23856144631.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.79
s5_sv_pct: 56.2
s5_dtc: 2.13
s5_pc_vol: 0.347
s5_em_5d_pct: 14.16
s5_div: -0.082
s5_wc_mat: 0.286
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: bb074010e7cde18d87081997a206cea768d62831df23c788aa936607fd86d19b
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -88.56 / 5.72 |
| Market Cap | $23.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.081 / 1.272 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9902 / 1.4592 / 0.679 |
| Primary 0.45d Spread / OI / DTE | 5.92% / 2025 / 31 |
| 25d Skew Norm / 5d Delta | 0.0280 / -0.0377 |
| 25d Call Wing (Spread / OI) | 9.01% / 1577.0 |
| 25d Put Wing (Spread / OI) | 15.13% / 1063.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.64%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.79 | 56.2% | 2.13 | 0.3471 | 14.16% | -0.0824 | 0.286 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 9.8% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $200.92 was 96% above CBRS's recorded price of $102.03 (13 analysts)
- **[medium] `options_skew_extreme`:** CBRS 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
