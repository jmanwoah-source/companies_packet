---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -55.45
quant_composite_score: 22.27
market_cap: 133170030000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.9
s5_sv_pct: 29.89
s5_dtc: 2.67
s5_pc_vol: 1.537
s5_em_5d_pct: 6.81
s5_div: -0.121
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 1af8468eb94e1993c08535716e31f5c1e22bbeab4fb85bff49f5948626fb5313
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.45 / 22.27 |
| Market Cap | $133.17B (Sweet Spot $2B-$80B: No) |
| Price | 342.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.319 / 0.850 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4685 / 0.5847 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 10.96% / 227 / 35 |
| 25d Skew Norm / 5d Delta | 0.0835 / -0.0109 |
| 25d Call Wing (Spread / OI) | 37.74% / 546.0 |
| 25d Put Wing (Spread / OI) | 41.79% / 824.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.63%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.9 | 29.89% | 2.67 | 1.5368 | 6.81% | -0.1211 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $456.85 was 42% above ETN's recorded price of $319.93 (26 analysts)
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.11) while the share price fell 4.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** ETN price down 4.9% with significantly lower volume (0 vs 2.86M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
