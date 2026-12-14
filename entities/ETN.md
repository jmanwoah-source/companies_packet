---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -62.36
quant_composite_score: 18.82
market_cap: 124463745000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.14
s5_sv_pct: 25.26
s5_dtc: 2.67
s5_pc_vol: 0.398
s5_em_5d_pct: 6.39
s5_div: -0.082
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 18654bd9d7a3c34f6066532fc978c12e87408183269b960472bfe90573dc5c65
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.36 / 18.82 |
| Market Cap | $124.46B (Sweet Spot $2B-$80B: No) |
| Price | 320.37 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.306 / 0.927 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4726 / 0.5849 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 270 / 32 |
| 25d Skew Norm / 5d Delta | 0.0724 / -0.0342 |
| 25d Call Wing (Spread / OI) | 17.32% / 268.0 |
| 25d Put Wing (Spread / OI) | 18.98% / 831.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.14 | 25.26% | 2.67 | 0.3976 | 6.39% | -0.0815 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $456.85 was 42% above ETN's recorded price of $320.37 (26 analysts)
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.11) while the share price fell 4.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** ETN price down 4.9% with significantly lower volume (0 vs 2.86M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
