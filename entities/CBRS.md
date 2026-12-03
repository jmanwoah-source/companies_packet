---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -85.16
quant_composite_score: 7.42
market_cap: 21348429114.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.68
s5_sv_pct: 51.72
s5_dtc: 1.79
s5_pc_vol: 0.494
s5_em_5d_pct: 13.06
s5_div: -0.24
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f0641b945cb25907ba7bd2fc61d058f7e81c8c8b7236b672e3c61b5f2a0af39f
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -85.16 / 7.42 |
| Market Cap | $21.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.115 / 1.188 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9006 / 1.4041 / 0.641 |
| Primary 0.45d Spread / OI / DTE | 44.44% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0141 / -0.1760 |
| 25d Call Wing (Spread / OI) | 108.52% / 0.0 |
| 25d Put Wing (Spread / OI) | 46.86% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.68 | 51.72% | 1.79 | 0.4938 | 13.06% | -0.2404 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 sat 71% above CBRS's price of $122.29 when this signal was computed (11 analysts)
- **[medium] `youtube_mention_spike`:** YouTube mentions of CBRS jumped to 3 in the last day, about 3.4x their recent average of 0.9 per day.
- **[medium] `trending_stock_bullish`:** CBRS is trending bullish with a 4.7% price move and positive sentiment shift

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
