---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -88.57
quant_composite_score: 5.72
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
s5_d30: -1.1
s5_sv_pct: 59.52
s5_dtc: 2.13
s5_pc_vol: 0.803
s5_em_5d_pct: 11.27
s5_div: 0.002
s5_wc_mat: 0.286
s5_updated: "2026-12-23"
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
wiki_state_hash: dcdf1dd45e498b6cb2a3e1945626b6797810a58534da507a028910b564c6fce4
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -88.57 / 5.72 |
| Market Cap | $32.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 142.52 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.054 / 1.245 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8653 / 1.4160 / 0.611 |
| Primary 0.45d Spread / OI / DTE | 9.95% / 836 / 58 |
| 25d Skew Norm / 5d Delta | 0.0259 / -0.0050 |
| 25d Call Wing (Spread / OI) | 15.69% / 311.0 |
| 25d Put Wing (Spread / OI) | 14.93% / 169.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.1 | 59.52% | 2.13 | 0.8026 | 11.27% | 0.0021 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `trending_stock_bullish`:** CBRS is trending bullish with a 1.8% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 54% above CBRS's recorded price of $127.89 (14 analysts)
- **[medium] `price_sentiment_divergence`:** CBRS price down 9.5% with significantly lower volume (0 vs 9.86M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
