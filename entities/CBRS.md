---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -92.34
quant_composite_score: 3.83
market_cap: 23867471259.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.84
s5_sv_pct: 48.56
s5_dtc: 1.79
s5_pc_vol: 0.378
s5_em_5d_pct: 14.64
s5_div: -0.062
s5_wc_mat: 0.286
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 5935e77fba9ca740deeb25568eeef94ee84defee004dab1b13047745ef8ff805
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -92.34 / 3.83 |
| Market Cap | $23.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.36 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.011 / 1.381 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0172 / 1.5014 / 0.677 |
| Primary 0.45d Spread / OI / DTE | 10.81% / 1530 / 38 |
| 25d Skew Norm / 5d Delta | 0.0794 / 0.0935 |
| 25d Call Wing (Spread / OI) | 8.16% / 2027.0 |
| 25d Put Wing (Spread / OI) | 29.63% / 1224.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.84 | 48.56% | 1.79 | 0.3777 | 14.64% | -0.0616 | 0.286 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 was 113% above CBRS's recorded price of $98.28 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CBRS surged to 149% of volume, well above its 20-day avg of 19%
- **[medium] `trending_stock_bearish`:** CBRS is trending bearish with a -6.7% price move and negative sentiment shift

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
