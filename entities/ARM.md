---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 83.49
quant_composite_score: 91.75
market_cap: 172687298870.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.27
s5_sv_pct: 58.74
s5_dtc: 2.58
s5_pc_vol: 2.319
s5_em_5d_pct: 10.45
s5_div: -0.103
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: fe4d639636788c3731c16748b40cf7d30edeed5c2196a85a7c1b77d688d785cc
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 83.49 / 91.75 |
| Market Cap | $172.69B (Sweet Spot $2B-$80B: No) |
| Price | 161.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.233 / 0.209 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7705 / 1.2266 / 0.628 |
| Primary 0.45d Spread / OI / DTE | 24.43% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0474 / -0.0985 |
| 25d Call Wing (Spread / OI) | 14.52% / 6.0 |
| 25d Put Wing (Spread / OI) | 26.67% / 1.0 |
| Risk Note |  | convexity_gate: spread 24.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.91%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.27 | 58.74% | 2.58 | 2.319 | 10.45% | -0.1028 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.42 was 48% above ARM's $179.63 price on Dec 4 (41 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 30% of volume, well above its 20-day avg of 19%
- **[medium] `sentiment_price_divergence`:** ARM sentiment reads bullish (0.50) while the share price fell 3.2% on Dec 2
<!-- STAGE5_END -->
