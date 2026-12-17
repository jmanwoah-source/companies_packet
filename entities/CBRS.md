---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -91.56
quant_composite_score: 4.22
market_cap: 23856144631.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.04
s5_sv_pct: 52.95
s5_dtc: 2.13
s5_pc_vol: 0.56
s5_em_5d_pct: 13.61
s5_div: -0.118
s5_wc_mat: 0.286
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fb51badbddafd856c5de3898f9cb8da1117883af7aacfe368f6e2d5675247baf
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -91.56 / 4.22 |
| Market Cap | $23.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.012 / 1.339 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8504 / 1.5517 / 0.548 |
| Primary 0.45d Spread / OI / DTE | 25.33% / 94 / 43 |
| 25d Skew Norm / 5d Delta | 0.0962 / -0.0098 |
| 25d Call Wing (Spread / OI) | 40.82% / 0.0 |
| 25d Put Wing (Spread / OI) | 15.17% / 28.0 |
| Risk Note |  | convexity_gate: spread 25.3%; OI 94 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.04 | 52.95% | 2.13 | 0.5601 | 13.61% | -0.1178 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 9.2% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 54% above CBRS's recorded price of $127.61 (14 analysts)
- **[medium] `price_sentiment_divergence`:** CBRS price up 17.1% with significantly lower volume (0 vs 10.93M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
