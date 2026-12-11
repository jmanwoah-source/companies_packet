---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -1.33
quant_composite_score: 49.34
market_cap: 278335494400.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 45.76
s5_dtc: 4.06
s5_pc_vol: 1.403
s5_em_5d_pct: 3.78
s5_div: 0.488
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e1baba7b03ce534ec11eff358813453da0f55954b842a88b5ad3930a34060990
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.33 / 49.34 |
| Market Cap | $278.34B (Sweet Spot $2B-$80B: No) |
| Price | 206.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.347 / 0.358 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2523 / 0.1970 / 1.281 |
| Primary 0.45d Spread / OI / DTE | 30.30% / 4021 / 35 |
| 25d Skew Norm / 5d Delta | 0.0614 / 0.0045 |
| 25d Call Wing (Spread / OI) | 26.87% / 3316.0 |
| 25d Put Wing (Spread / OI) | 13.93% / 896.0 |
| Risk Note |  | convexity_gate: spread 30.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.58%), QTUM (1.52%), JEDI (0.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 45.76% | 4.06 | 1.4034 | 3.78% | 0.4885 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 96th percentile of its 1-year range (1.40): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 71% of volume, well above its 20-day avg of 15%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 68% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
