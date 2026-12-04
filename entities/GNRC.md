---
ticker: GNRC
name: "Generac Holdings Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -15.08
quant_composite_score: 42.46
market_cap: 12928619130.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.06
s5_sv_pct: 48.53
s5_dtc: 2.56
s5_pc_vol: 0.486
s5_em_5d_pct: 7.77
s5_div: -0.016
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7aa8ea5f9a19660e2ec484ea664b5eb9fdb6ae464a707d720aa32ab84c0dd375
---

# Generac Holdings Inc. (GNRC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.08 / 42.46 |
| Market Cap | $12.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 219.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.558 / 0.687 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5203 / 0.7608 / 0.684 |
| Primary 0.45d Spread / OI / DTE | 25.20% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.1138 / -0.0364 |
| 25d Call Wing (Spread / OI) | 58.41% / 0.0 |
| 25d Put Wing (Spread / OI) | 39.05% / 0.0 |
| Risk Note |  | convexity_gate: spread 25.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.06 | 48.53% | 2.56 | 0.4863 | 7.77% | -0.0162 | 0.0 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in GNRC rose 25% to 3.39M shares (5.9% of float, ~2.6 days to cover)
- **[medium] `sentiment_price_divergence`:** GNRC sentiment reads bearish (-0.75) while the share price rose 2.1% on Dec 3
- **[medium] `analyst_target_divergence`:** Analyst mean target $289.06 was 25% above GNRC's $229.94 price on Dec 3 (18 analysts)
<!-- STAGE5_END -->
