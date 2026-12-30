---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.34
quant_composite_score: 5.33
market_cap: 29745991373.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -99.93
s5_sv_pct: 48.6
s5_dtc: 2.52
s5_pc_vol: 1.025
s5_em_5d_pct: 11.27
s5_div: 0.606
s5_wc_mat: 0.286
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 1ff77d64850190746f25d824960a8941749be0627a1a7c896f2fa665a6639fe8
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.34 / 5.33 |
| Market Cap | $29.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.050 / 1.273 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9332 / 1.3720 / 0.680 |
| Primary 0.45d Spread / OI / DTE | 8.70% / 350 / 51 |
| 25d Skew Norm / 5d Delta | 0.0340 / -0.0028 |
| 25d Call Wing (Spread / OI) | 17.54% / 827.0 |
| 25d Put Wing (Spread / OI) | 6.74% / 192.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 43, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -99.93 | 48.6% | 2.52 | 1.0252 | 11.27% | 0.6057 | 0.286 |

### PRO Anomalies
- **[medium] `trending_stock_bearish`:** CBRS is trending bearish with a -4.1% price move and negative sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 65% above CBRS's recorded price of $118.96 (14 analysts)
- **[medium] `price_sentiment_divergence`:** CBRS price down 4.5% with significantly lower volume (0 vs 8.27M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
