---
ticker: ITRI
name: "Itron, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -31.57
quant_composite_score: 34.22
market_cap: 4464111512.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 51.2
s5_sv_pct: 52.91
s5_dtc: 10.39
s5_pc_vol: 0.667
s5_em_5d_pct: 3.23
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2735d5a7be48f93baf5b8130eb8075f8cc2f1f37ee06b7be500003e150533018
---

# Itron, Inc. (ITRI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.57 / 34.22 |
| Market Cap | $4.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.386 / 0.663 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3187 / 0.3394 / 0.939 |
| Primary 0.45d Spread / OI / DTE | 87.77% / 2 / 58 |
| 25d Skew Norm / 5d Delta | 0.1779 / 0.7364 |
| 25d Call Wing (Spread / OI) | 146.27% / 22.0 |
| 25d Put Wing (Spread / OI) | 136.84% / 30.0 |
| Risk Note |  | convexity_gate: spread 87.8%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 51.2 | 52.91% | 10.39 | 0.6667 | 3.23% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $129.67 was 30% above ITRI's recorded price of $99.29 (9 analysts)
- **[medium] `options_pc_ratio_extreme`:** ITRI put/call volume ratio reached the 98th percentile of its 1-year range (20.50): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ITRI sentiment reads bullish (0.50) while the share price fell 5.6% on Dec 10
<!-- STAGE5_END -->
