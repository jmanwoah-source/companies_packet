---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 32.54
quant_composite_score: 66.27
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
s5_d30: 9.58
s5_sv_pct: 51.98
s5_dtc: 2.58
s5_pc_vol: 2.028
s5_em_5d_pct: 11.55
s5_div: 0.026
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 211f8a93f975f011a9d5d73eeeb7c1d4b57a9263207715e3494f8229b14bb83a
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.54 / 66.27 |
| Market Cap | $172.69B (Sweet Spot $2B-$80B: No) |
| Price | 161.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.679 / 0.393 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7491 / 1.1493 / 0.652 |
| Primary 0.45d Spread / OI / DTE | 17.65% / 980 / 37 |
| 25d Skew Norm / 5d Delta | 0.1609 / 0.1135 |
| 25d Call Wing (Spread / OI) | 17.48% / 877.0 |
| 25d Put Wing (Spread / OI) | 14.10% / 7344.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.91%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.58 | 51.98% | 2.58 | 2.0281 | 11.55% | 0.0265 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $269.11 was 75% above ARM's recorded price of $153.43 (40 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 155% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bearish (-0.50) while the share price rose 2.8% on Dec 8
<!-- STAGE5_END -->
