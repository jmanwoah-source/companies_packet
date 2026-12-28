---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -87.74
quant_composite_score: 6.13
market_cap: 29745991373.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.26
s5_sv_pct: 56.99
s5_dtc: 2.52
s5_pc_vol: 0.406
s5_em_5d_pct: 10.24
s5_div: 0.566
s5_wc_mat: 0.286
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 14e1f5bdedb6b81c8918c098d7767f51e7d5dbb87875abe573972f325949d5e9
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.74 / 6.13 |
| Market Cap | $29.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.057 / 1.217 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8928 / 1.3470 / 0.663 |
| Primary 0.45d Spread / OI / DTE | 5.45% / 561 / 53 |
| 25d Skew Norm / 5d Delta | 0.0100 / -0.0159 |
| 25d Call Wing (Spread / OI) | 7.41% / 179.0 |
| 25d Put Wing (Spread / OI) | 9.63% / 192.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.26 | 56.99% | 2.52 | 0.4061 | 10.24% | 0.5662 | 0.286 |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** CBRS is trending bearish with a -7.2% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 50% above CBRS's recorded price of $131.31 (14 analysts)
- **[high] `volume_drop_anomaly`:** CBRS shows unusual volume drop: 2.49M vs 8.84M average (0.3x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
