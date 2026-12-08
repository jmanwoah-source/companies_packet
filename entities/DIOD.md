---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -9.24
quant_composite_score: 45.38
market_cap: 3847051507.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 55.44
s5_dtc: 3.3
s5_pc_vol: 0.167
s5_em_5d_pct: 9.97
s5_div: 0.077
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a47a94e30e0a60996a9eff7b6db20b0a2fad0364ba53ed635f506909185fc31a
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.24 / 45.38 |
| Market Cap | $3.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.469 / 0.548 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7312 / 1.0817 / 0.676 |
| Primary 0.45d Spread / OI / DTE | 75.23% / 0 / 38 |
| 25d Skew Norm / 5d Delta | -0.0470 / -0.1693 |
| 25d Call Wing (Spread / OI) | 148.15% / 0.0 |
| 25d Put Wing (Spread / OI) | 121.43% / 8.0 |
| Risk Note |  | convexity_gate: spread 75.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.44% | 3.3 | 0.1667 | 9.97% | 0.0774 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $121.40 was 51% above DIOD's recorded price of $80.34 (5 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DIOD surged to 226% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** DIOD sentiment reads bullish (1.00) while the share price fell 0.8% on Dec 7
<!-- STAGE5_END -->
