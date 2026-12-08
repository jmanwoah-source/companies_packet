---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 59.12
quant_composite_score: 79.56
market_cap: 24396000000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.08
s5_sv_pct: 30.25
s5_dtc: 1.72
s5_pc_vol: 0.691
s5_em_5d_pct: 16.01
s5_div: 0.124
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 386e165684cc39a47f290a70a49069c1f682b0baedf03a9942fa059a8bac8698
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.12 / 79.56 |
| Market Cap | $24.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.65 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.832 / 0.254 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1083 / 1.6829 / 0.659 |
| Primary 0.45d Spread / OI / DTE | 8.70% / 6109 / 38 |
| 25d Skew Norm / 5d Delta | 0.0871 / 0.0172 |
| 25d Call Wing (Spread / OI) | 13.59% / 3363.0 |
| 25d Put Wing (Spread / OI) | 10.34% / 12804.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.08 | 30.25% | 1.72 | 0.6913 | 16.01% | 0.1241 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRWV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $226.62 was 141% above NBIS's recorded price of $93.71 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NBIS surged to 43% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** NBIS price down 7.8% with lower than average volume (20.62M vs 32.01M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
