---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -91.52
quant_composite_score: 4.24
market_cap: 23856144631.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -58.61
s5_sv_pct: 52.95
s5_dtc: 2.13
s5_pc_vol: 0.464
s5_em_5d_pct: 13.81
s5_div: 0.009
s5_wc_mat: 0.286
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d93058b98b83ecdb6202d587edbd64e4dda4fcddd61f04e6e1c74c1f84d8ff5e
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -91.52 / 4.24 |
| Market Cap | $23.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.013 / 1.337 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9544 / 1.5029 / 0.635 |
| Primary 0.45d Spread / OI / DTE | 12.32% / 1043 / 35 |
| 25d Skew Norm / 5d Delta | 0.1060 / 0.0749 |
| 25d Call Wing (Spread / OI) | 20.29% / 641.0 |
| 25d Put Wing (Spread / OI) | 26.09% / 1477.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -58.61 | 52.95% | 2.13 | 0.4644 | 13.81% | 0.0085 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `trending_stock_bullish`:** CBRS is trending bullish with a 4.3% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $200.92 was 99% above CBRS's recorded price of $100.69 (13 analysts)
- **[medium] `analyst_called_it`:** CBRS fell 21.4% over the 5 sessions to Dec 10. Kevin Cassidy at Rosenblatt Securities cut its price target to $170 on Nov 9, 24 days before the move began. Of the 4 firms that published a price target on CBRS in the 90 days before the move, 4 had revised downward, 0 had revised upward and 0 left targets unchanged.

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
