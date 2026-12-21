---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -5.68
quant_composite_score: 47.16
market_cap: 208173674023.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.42
s5_sv_pct: 24.28
s5_dtc: 2.74
s5_pc_vol: 3.038
s5_em_5d_pct: 5.64
s5_div: 0.139
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0535c09a1ae145fd7ff565be4583c068fd72ab1a679a558b78d0fbb51441a279
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.68 / 47.16 |
| Market Cap | $208.17B (Sweet Spot $2B-$80B: No) |
| Price | 83.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.372 / 0.420 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4282 / 0.3646 / 1.175 |
| Primary 0.45d Spread / OI / DTE | 5.13% / 5938 / 60 |
| 25d Skew Norm / 5d Delta | -0.0107 / -0.0214 |
| 25d Call Wing (Spread / OI) | 5.00% / 2940.0 |
| 25d Put Wing (Spread / OI) | 16.00% / 5081.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.97%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.42 | 24.28% | 2.74 | 3.0375 | 5.64% | 0.1387 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $155.28 was 85% above BABA's recorded price of $83.58 (40 analysts)
- **[medium] `options_pc_ratio_extreme`:** BABA put/call volume ratio reached the 98th percentile of its 1-year range (3.04): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** BABA price down 2.9% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
