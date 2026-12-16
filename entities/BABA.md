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
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.41
s5_sv_pct: 24.69
s5_dtc: 2.74
s5_pc_vol: 0.412
s5_em_5d_pct: 5.84
s5_div: 0.147
s5_wc_mat: null
s5_updated: "2026-12-16"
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
- signal/sympathy_lag
wiki_state_hash: c35f308753bea0bdf415453a6c79912d3ff0887e00534d8c9ac89827cfb2ac02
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
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.276 / 0.769 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4292 / 0.4062 / 1.057 |
| Primary 0.45d Spread / OI / DTE | 9.38% / 3188 / 30 |
| 25d Skew Norm / 5d Delta | 0.0107 / -0.0086 |
| 25d Call Wing (Spread / OI) | 6.94% / 9342.0 |
| 25d Put Wing (Spread / OI) | 19.72% / 10029.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.41 | 24.69% | 2.74 | 0.4119 | 5.84% | 0.1468 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $154.85 was 86% above BABA's recorded price of $82.90 (40 analysts)
- **[medium] `price_sentiment_divergence`:** BABA price down 2.9% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** BABA 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
