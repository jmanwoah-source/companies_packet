---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 76.61
quant_composite_score: 88.31
market_cap: 172687298870.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 50.88
s5_dtc: 2.58
s5_pc_vol: 1.443
s5_em_5d_pct: 11.48
s5_div: 0.055
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 4866d5940e50d62052ec3c295e12c9a1846b650356793070f8acd8033e51ee2c
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 76.61 / 88.31 |
| Market Cap | $172.69B (Sweet Spot $2B-$80B: No) |
| Price | 161.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 1.086 / 0.227 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8315 / 1.1777 / 0.706 |
| Primary 0.45d Spread / OI / DTE | 14.39% / 995 / 39 |
| 25d Skew Norm / 5d Delta | 0.0987 / 0.0119 |
| 25d Call Wing (Spread / OI) | 11.20% / 1336.0 |
| 25d Put Wing (Spread / OI) | 5.97% / 2010.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.91%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 50.88% | 2.58 | 1.4434 | 11.48% | 0.0548 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.42 was 65% above ARM's recorded price of $161.39 (41 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 30% of volume, well above its 20-day avg of 19%
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bullish (0.50) while the share price fell 3.2% on Dec 2
<!-- STAGE5_END -->
