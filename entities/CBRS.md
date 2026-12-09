---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -91.5
quant_composite_score: 4.25
market_cap: 23867471259.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.3
s5_sv_pct: 47.1
s5_dtc: 1.79
s5_pc_vol: 0.254
s5_em_5d_pct: 14.16
s5_div: -0.025
s5_wc_mat: 0.286
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0e2913d0b6a8ef9de44d3437b9650df4ce904c4ee7eb5fc63e4c0c380dd6dd47
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -91.50 / 4.25 |
| Market Cap | $23.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.015 / 1.338 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9129 / 1.4787 / 0.617 |
| Primary 0.45d Spread / OI / DTE | 23.73% / 1710 / 37 |
| 25d Skew Norm / 5d Delta | 0.1133 / 0.0763 |
| 25d Call Wing (Spread / OI) | 18.18% / 3013.0 |
| 25d Put Wing (Spread / OI) | 15.73% / 831.0 |
| Risk Note |  | convexity_gate: spread 23.7% |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.3 | 47.1% | 1.79 | 0.2541 | 14.16% | -0.0252 | 0.286 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** CBRS is trending bullish with a 6.6% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $208.92 was 117% above CBRS's recorded price of $96.19 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CBRS surged to 61% of volume, well above its 20-day avg of 20%

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
