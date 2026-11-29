---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -89.93
quant_composite_score: 5.03
market_cap: 21348429114.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -5.24
s5_sv_pct: 44.47
s5_dtc: 1.79
s5_pc_vol: 0.366
s5_em_5d_pct: 13.4
s5_div: -0.017
s5_wc_mat: 0.286
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/normal
- action/clean_short
- signal/skew_extreme
wiki_state_hash: a5836db36dd03209e2cdbc188d74bf017e235d19663c20f888670a162b0be90e
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -89.93 / 5.03 |
| Market Cap | $21.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.24 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | -0.013 / 1.236 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9249 / 1.3610 / 0.680 |
| Primary 0.45d Spread / OI / DTE | 11.11% / 383 / 48 |
| 25d Skew Norm / 5d Delta | 0.1619 / N/A |
| 25d Call Wing (Spread / OI) | 17.28% / 1572.0 |
| 25d Put Wing (Spread / OI) | 9.79% / 1359.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.50%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.24 | 44.47% | 1.79 | 0.3658 | 13.4% | -0.017 | 0.286 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 sits 123% above current price $94.24 for CBRS (11 analysts)
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 5.1% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** CBRS price up 5.1% with significantly lower volume (5.09M vs 13.85M average, 0.4x), weak move that may not be sustainable

### Active Narratives
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
- Oracle Adds Google TPUs and Cerebras to OCI, Expands Nvidia Deal *(sent=0.7727272727272727)*
<!-- STAGE5_END -->
