---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -24.48
quant_composite_score: 37.76
market_cap: 212331167708.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 35.69
s5_sv_pct: 28.06
s5_dtc: 5.07
s5_pc_vol: 0.695
s5_em_5d_pct: 5.64
s5_div: 0.15
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a9e1cf0ba5bb5645ac3195b553f6c22ad3d8b0180fa29070592397eddc0d9a2a
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.48 / 37.76 |
| Market Cap | $212.33B (Sweet Spot $2B-$80B: No) |
| Price | 85.29 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.296 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4550 / 0.2392 / 1.902 |
| Primary 0.45d Spread / OI / DTE | 2.38% / 4628 / 51 |
| 25d Skew Norm / 5d Delta | -0.0284 / 0.0232 |
| 25d Call Wing (Spread / OI) | 6.94% / 4159.0 |
| 25d Put Wing (Spread / OI) | 2.47% / 8238.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.08%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 35.69 | 28.06% | 5.07 | 0.695 | 5.64% | 0.1504 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $154.82 was 89% above BABA's recorded price of $81.68 (40 analysts)
- **[medium] `price_sentiment_divergence`:** BABA price down 2.4% with significantly lower volume (0 vs 8.29M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** BABA put/call volume ratio reached the 98th percentile of its 1-year range (3.04): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
