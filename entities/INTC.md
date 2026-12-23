---
ticker: INTC
name: "Intel Corp."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -25.87
quant_composite_score: 37.07
market_cap: 290464750000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.51
s5_sv_pct: 42.6
s5_dtc: 1.44
s5_pc_vol: 0.488
s5_em_5d_pct: 9.01
s5_div: -0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 237da008c35200ab3ae47f118d1e0134aad907ba958f2f4a7349aa44f0b71052
---

# Intel Corp. (INTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -25.87 / 37.07 |
| Market Cap | $290.46B (Sweet Spot $2B-$80B: No) |
| Price | 54.65 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.498 / 0.723 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6651 / 0.7913 / 0.841 |
| Primary 0.45d Spread / OI / DTE | 1.85% / 30936 / 58 |
| 25d Skew Norm / 5d Delta | 0.0236 / -0.0583 |
| 25d Call Wing (Spread / OI) | 3.32% / 16684.0 |
| 25d Put Wing (Spread / OI) | 3.55% / 21954.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.06%), XSD (1.54%), DTCR (1.30%), QTUM (0.73%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.51 | 42.6% | 1.44 | 0.4876 | 9.01% | -0.044 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GFS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $86.81 was 52% above INTC's recorded price of $56.87 (42 analysts)
- **[medium] `sentiment_price_divergence`:** INTC sentiment reads bullish (0.07) while the share price fell 3.9% on Dec 22
- **[medium] `price_sentiment_divergence`:** INTC price down 3.9% with significantly lower volume (0 vs 95.83M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
