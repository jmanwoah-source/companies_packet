---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -83.42
quant_composite_score: 8.29
market_cap: 23867471259.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.64
s5_sv_pct: 46.38
s5_dtc: 1.79
s5_pc_vol: 0.405
s5_em_5d_pct: 14.23
s5_div: -0.087
s5_wc_mat: null
s5_updated: "2026-12-07"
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
wiki_state_hash: ee23f4cb99f9e0440ef38aa38f89f7e7177298fbe3bc0b279529ce9f0afe4a34
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.42 / 8.29 |
| Market Cap | $23.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.078 / 1.099 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9886 / 1.5464 / 0.639 |
| Primary 0.45d Spread / OI / DTE | 56.84% / 12 / 46 |
| 25d Skew Norm / 5d Delta | 0.0311 / 0.0452 |
| 25d Call Wing (Spread / OI) | 61.73% / 16.0 |
| 25d Put Wing (Spread / OI) | 34.01% / 3.0 |
| Risk Note |  | convexity_gate: spread 56.8%; OI 12 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.64 | 46.38% | 1.79 | 0.4047 | 14.23% | -0.0874 | None |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** CBRS is trending bearish with a -7.7% price move and negative sentiment shift
- **[medium] `sentiment_price_divergence`:** CBRS sentiment reads bullish (0.50) while the share price fell 7.8% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.18 was 99% above CBRS's recorded price of $105.36 (11 analysts)

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
