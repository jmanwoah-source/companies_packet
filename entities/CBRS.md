---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -88.09
quant_composite_score: 5.96
market_cap: 21348429114.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 31.78
s5_sv_pct: 48.73
s5_dtc: 1.79
s5_pc_vol: 0.78
s5_em_5d_pct: 13.33
s5_div: 0.142
s5_wc_mat: 0.286
s5_updated: "2026-11-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f6e78b36e8af8911641926436be4c0b2ed8edb6c9b87df3603767cbbf52ed84f
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -88.09 / 5.96 |
| Market Cap | $21.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.24 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.015 / 1.188 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8975 / 1.3610 / 0.659 |
| Primary 0.45d Spread / OI / DTE | 13.70% / 2829 / 46 |
| 25d Skew Norm / 5d Delta | 0.0895 / N/A |
| 25d Call Wing (Spread / OI) | 19.18% / 1130.0 |
| 25d Put Wing (Spread / OI) | 8.28% / 1388.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -18, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-11-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.78 | 48.73% | 1.79 | 0.7799 | 13.33% | 0.1422 | 0.286 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 5.6% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** CBRS price up 5.6% with lower than average volume (10.42M vs 13.99M average, 0.7x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 sits 123% above current price $94.24 for CBRS (11 analysts)

### Active Narratives
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
- Oracle Adds Google TPUs and Cerebras to OCI, Expands Nvidia Deal *(sent=0.7727272727272727)*
<!-- STAGE5_END -->
