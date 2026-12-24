---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.74
quant_composite_score: 5.13
market_cap: 32285421449.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -52.77
s5_sv_pct: 56.55
s5_dtc: 2.13
s5_pc_vol: 0.738
s5_em_5d_pct: 10.03
s5_div: 0.138
s5_wc_mat: 0.286
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 606b92e8f8bccc8abb5b4a51dfdbb7aeb977d1b4fb1b0624a980d1fab40c7a37
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.74 / 5.13 |
| Market Cap | $32.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 142.52 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.049 / 1.288 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8324 / 1.3468 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 362 / 57 |
| 25d Skew Norm / 5d Delta | 0.0368 / 0.0059 |
| 25d Call Wing (Spread / OI) | 14.55% / 198.0 |
| 25d Put Wing (Spread / OI) | 10.53% / 195.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.01%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -52.77 | 56.55% | 2.13 | 0.7377 | 10.03% | 0.1382 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CBRS sentiment reads bearish (-0.56) while the share price rose 1.9% on Dec 23
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 51% above CBRS's recorded price of $130.30 (14 analysts)
- **[medium] `trending_stock_bullish`:** CBRS is trending bullish with a 1.9% price move and positive sentiment shift

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
