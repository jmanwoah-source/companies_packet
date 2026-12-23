---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -7.11
quant_composite_score: 46.45
market_cap: 208173674023.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 59.36
s5_sv_pct: 34.67
s5_dtc: 2.74
s5_pc_vol: 0.655
s5_em_5d_pct: 5.36
s5_div: -0.165
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: f40e31a78cc877d5ddd7a67fb5b1b2d1b8493d7ef9e973e70b39dcab9220eca4
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.11 / 46.45 |
| Market Cap | $208.17B (Sweet Spot $2B-$80B: No) |
| Price | 83.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.366 / 0.427 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4243 / 0.2801 / 1.515 |
| Primary 0.45d Spread / OI / DTE | 8.92% / 5827 / 58 |
| 25d Skew Norm / 5d Delta | -0.0443 / 0.0537 |
| 25d Call Wing (Spread / OI) | 5.64% / 6294.0 |
| 25d Put Wing (Spread / OI) | 6.45% / 6283.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.97%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 59.36 | 34.67% | 2.74 | 0.6547 | 5.36% | -0.1652 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $153.89 was 81% above BABA's recorded price of $84.65 (40 analysts)
- **[medium] `options_pc_ratio_extreme`:** BABA put/call volume ratio reached the 98th percentile of its 1-year range (3.04): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** BABA price down 2.9% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
