---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.1
quant_composite_score: 5.45
market_cap: 23856144631.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.26
s5_sv_pct: 48.35
s5_dtc: 2.13
s5_pc_vol: 0.459
s5_em_5d_pct: 13.88
s5_div: -0.175
s5_wc_mat: 0.286
s5_updated: "2026-12-16"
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
wiki_state_hash: b47028cf311f6ed22bd64293fe2e68afd23dd519bb01f91e8f034bc449b84e01
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.10 / 5.45 |
| Market Cap | $23.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.060 / 1.272 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9732 / 1.4537 / 0.669 |
| Primary 0.45d Spread / OI / DTE | 4.21% / 3545 / 30 |
| 25d Skew Norm / 5d Delta | 0.0684 / -0.0376 |
| 25d Call Wing (Spread / OI) | 15.73% / 1231.0 |
| 25d Put Wing (Spread / OI) | 10.10% / 1217.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.26 | 48.35% | 2.13 | 0.4594 | 13.88% | -0.175 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 11.4% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $200.92 was 84% above CBRS's recorded price of $108.97 (13 analysts)
- **[medium] `price_sentiment_divergence`:** CBRS price up 6.8% with significantly lower volume (0 vs 10.42M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
