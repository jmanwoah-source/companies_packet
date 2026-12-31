---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.03
quant_composite_score: 5.48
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
s5_d30: -37.88
s5_sv_pct: 42.87
s5_dtc: 2.52
s5_pc_vol: 0.546
s5_em_5d_pct: 11.89
s5_div: 0.649
s5_wc_mat: 0.286
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4ecff961c8a53732672880706eff6a96ea16bf924c2752401ce187c4bf802ed1
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.03 / 5.48 |
| Market Cap | $29.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.016 / 1.226 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9593 / 1.2602 / 0.761 |
| Primary 0.45d Spread / OI / DTE | 7.41% / 549 / 50 |
| 25d Skew Norm / 5d Delta | 0.0576 / N/A |
| 25d Call Wing (Spread / OI) | 16.67% / 1016.0 |
| 25d Put Wing (Spread / OI) | 11.32% / 124.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.88 | 42.87% | 2.52 | 0.5465 | 11.89% | 0.6488 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `trending_stock_bearish`:** CBRS is trending bearish with a -4.3% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 72% above CBRS's recorded price of $114.18 (14 analysts)
- **[medium] `price_sentiment_divergence`:** CBRS price down 4.0% with lower than average volume (4.43M vs 7.96M average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
