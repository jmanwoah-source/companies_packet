---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.81
quant_composite_score: 64.91
market_cap: 197725299815.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.78
s5_sv_pct: 36.09
s5_dtc: 4.34
s5_pc_vol: 3.012
s5_em_5d_pct: 9.62
s5_div: 0.238
s5_wc_mat: null
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 7790dc0a3d92a91bb46da3ea2c332b12d9b5284f1b5f07b5b2af27fab39f2a74
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.81 / 64.91 |
| Market Cap | $197.73B (Sweet Spot $2B-$80B: No) |
| Price | 184.79 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.622 / 0.361 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7567 / 0.8325 / 0.909 |
| Primary 0.45d Spread / OI / DTE | 6.68% / 241 / 50 |
| 25d Skew Norm / 5d Delta | 0.0745 / N/A |
| 25d Call Wing (Spread / OI) | 7.41% / 317.0 |
| 25d Put Wing (Spread / OI) | 9.97% / 3693.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: QTUM (1.28%), SMH (1.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.78 | 36.09% | 4.34 | 3.0121 | 9.62% | 0.2379 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $264.91 was 51% above ARM's recorded price of $175.40 (40 analysts)
- **[medium] `options_pc_ratio_extreme`:** ARM put/call volume ratio reached the 98th percentile of its 1-year range (3.01): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ARM price down 2.4% with lower than average volume (3.39M vs 5.15M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
