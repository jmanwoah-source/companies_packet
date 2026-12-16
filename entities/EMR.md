---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -43.99
quant_composite_score: 28.01
market_cap: 84692868000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.54
s5_sv_pct: 56.26
s5_dtc: 3.77
s5_pc_vol: 0.222
s5_em_5d_pct: 4.74
s5_div: 0.153
s5_wc_mat: 0.123
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e4687ddf8c3a99f76aa2e64e6a95e0bd93f610dc6ba00f0aafa6d96ee6e3cc89
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.99 / 28.01 |
| Market Cap | $84.69B (Sweet Spot $2B-$80B: No) |
| Price | 154.38 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.417 / 0.818 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3412 / 0.4178 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 10.31% / 592 / 30 |
| 25d Skew Norm / 5d Delta | 0.1794 / 0.0726 |
| 25d Call Wing (Spread / OI) | 10.17% / 2822.0 |
| 25d Put Wing (Spread / OI) | 17.05% / 693.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.54 | 56.26% | 3.77 | 0.2219 | 4.74% | 0.1527 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price down 2.6% with significantly lower volume (0 vs 3.03M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.22) while the share price fell 5.3% on Dec 9
<!-- STAGE5_END -->
