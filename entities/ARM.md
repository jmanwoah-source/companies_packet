---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.53
quant_composite_score: 64.77
market_cap: 167936500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.42
s5_sv_pct: 64.6
s5_dtc: 3.29
s5_pc_vol: 4.348
s5_em_5d_pct: 11.55
s5_div: 0.216
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 86032e6a51adcd1b773216c834ebbe205c69060e60c8acaf616175427e180277
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.53 / 64.77 |
| Market Cap | $167.94B (Sweet Spot $2B-$80B: No) |
| Price | 156.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.577 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8008 / 1.0889 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 18.11% / 2731 / 35 |
| 25d Skew Norm / 5d Delta | 0.1101 / 0.0107 |
| 25d Call Wing (Spread / OI) | 16.30% / 7384.0 |
| 25d Put Wing (Spread / OI) | 10.00% / 2016.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.87%), QTUM (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.42 | 64.6% | 3.29 | 4.3475 | 11.55% | 0.2159 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $269.11 was 76% above ARM's recorded price of $152.12 (40 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 30% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bullish (0.33) while the share price fell 5.6% on Dec 10
<!-- STAGE5_END -->
