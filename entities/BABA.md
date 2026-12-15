---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -52.29
quant_composite_score: 23.86
market_cap: 217135941465.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -44.0
s5_sv_pct: 31.58
s5_dtc: 2.74
s5_pc_vol: 0.572
s5_em_5d_pct: 6.12
s5_div: 0.029
s5_wc_mat: null
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 51ad3fdab37c25d02d7cbfc1fac2cb2929db05b15b0000d437d1b2594b37aacf
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.29 / 23.86 |
| Market Cap | $217.14B (Sweet Spot $2B-$80B: No) |
| Price | 87.22 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.276 / 0.769 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4259 / 0.4173 / 1.020 |
| Primary 0.45d Spread / OI / DTE | 3.08% / 2576 / 31 |
| 25d Skew Norm / 5d Delta | 0.0484 / 0.0015 |
| 25d Call Wing (Spread / OI) | 3.70% / 8859.0 |
| 25d Put Wing (Spread / OI) | 2.49% / 9966.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -44.0 | 31.58% | 2.74 | 0.5724 | 6.12% | 0.0294 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $155.13 was 81% above BABA's recorded price of $85.35 (40 analysts)
- **[medium] `options_skew_extreme`:** BABA 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** BABA price down 2.1% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
