---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -5.07
quant_composite_score: 47.47
market_cap: 25480800000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.94
s5_sv_pct: 48.64
s5_dtc: 1.67
s5_pc_vol: 0.708
s5_em_5d_pct: 12.3
s5_div: 0.336
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e20cadb98de2be65f96755237e7a2ea0fb74cb5c647b69c8b2443e5b87064944
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.07 / 47.47 |
| Market Cap | $25.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.17 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.583 / 0.626 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9991 / 1.1382 / 0.878 |
| Primary 0.45d Spread / OI / DTE | 7.11% / 1289 / 57 |
| 25d Skew Norm / 5d Delta | 0.0148 / -0.0334 |
| 25d Call Wing (Spread / OI) | 10.64% / 801.0 |
| 25d Put Wing (Spread / OI) | 4.71% / 1830.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.94 | 48.64% | 1.67 | 0.7083 | 12.3% | 0.3357 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRWV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $218.27 was 129% above NBIS's recorded price of $95.31 (22 analysts)
- **[medium] `price_sentiment_divergence`:** NBIS price up 2.5% with lower than average volume (11.42M vs 21.58M average, 0.5x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NBIS sentiment reads bullish (0.15) while the share price fell 6.4% on Dec 22
<!-- STAGE5_END -->
