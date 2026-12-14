---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 33.59
quant_composite_score: 66.79
market_cap: 167936500000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.42
s5_sv_pct: 43.66
s5_dtc: 3.29
s5_pc_vol: 1.292
s5_em_5d_pct: 10.93
s5_div: 0.105
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4dafdc3af8ac0688b4bf8c93a02e0a54c13249ac1a5da899aac2ed4981d6b791
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.59 / 66.79 |
| Market Cap | $167.94B (Sweet Spot $2B-$80B: No) |
| Price | 156.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.615 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8091 / 1.1009 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 12.80% / 804 / 32 |
| 25d Skew Norm / 5d Delta | 0.0643 / -0.0966 |
| 25d Call Wing (Spread / OI) | 16.09% / 967.0 |
| 25d Put Wing (Spread / OI) | 9.06% / 2211.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.87%), QTUM (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.42 | 43.66% | 3.29 | 1.2916 | 10.93% | 0.105 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $269.11 was 71% above ARM's recorded price of $156.95 (40 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 30% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bullish (0.33) while the share price fell 5.6% on Dec 10
<!-- STAGE5_END -->
