---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -86.82
quant_composite_score: 6.59
market_cap: 21348429114.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 116.01
s5_sv_pct: 48.73
s5_dtc: 1.79
s5_pc_vol: 0.78
s5_em_5d_pct: 13.33
s5_div: -0.057
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 3edf119fee22f7a710d1eb6d798894fa0bd7a4b5616fa5e377743b7f14b95816
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -86.82 / 6.59 |
| Market Cap | $21.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.24 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.061 / 1.188 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8883 / 1.3562 / 0.655 |
| Primary 0.45d Spread / OI / DTE | 7.18% / 1173 / 45 |
| 25d Skew Norm / 5d Delta | 0.0369 / N/A |
| 25d Call Wing (Spread / OI) | 14.43% / 3030.0 |
| 25d Put Wing (Spread / OI) | 11.94% / 3758.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -19, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 116.01 | 48.73% | 1.79 | 0.7799 | 13.33% | -0.0569 | None |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 24.3% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 sits 111% above current price $99.56 for CBRS (11 analysts)
- **[medium] `news_catalyst`:** CBRS traded up 16.49% at $115.98 early Tuesday, the morning Nvidia and Cerebras announced a multiyear agentic inference collaboration: Nvidia GB300 NVL72 racks handle prompt processing and Cerebras CS-3 systems handle token generation. Financial terms were not disclosed, so the revenue impact cannot yet be sized.

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
