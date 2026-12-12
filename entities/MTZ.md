---
ticker: MTZ
name: "MasTec, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -33.49
quant_composite_score: 33.26
market_cap: 13541823381.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.37
s5_sv_pct: 54.06
s5_dtc: 3.22
s5_pc_vol: 0.727
s5_em_5d_pct: 9.69
s5_div: 0.604
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 730bf300e9fe6b2679f7507ca4b011b44957578f5f85239715848cc8e4c5e122
---

# MasTec, Inc. (MTZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -33.49 / 33.26 |
| Market Cap | $13.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 168.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.425 / 0.721 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6546 / 0.9548 / 0.686 |
| Primary 0.45d Spread / OI / DTE | 19.64% / 82 / 35 |
| 25d Skew Norm / 5d Delta | 0.0516 / N/A |
| 25d Call Wing (Spread / OI) | 31.58% / 235.0 |
| 25d Put Wing (Spread / OI) | 32.73% / 403.0 |
| Risk Note |  | convexity_gate: spread 19.6%; OI 82 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MYRG]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.37 | 54.06% | 3.22 | 0.7267 | 9.69% | 0.6042 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $294.65 was 77% above MTZ's recorded price of $165.69 (23 analysts)
- **[medium] `price_sentiment_divergence`:** MTZ price down 7.4% with lower than average volume (1.07M vs 1.71M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** MTZ sentiment reads bullish (0.33) while the share price fell 7.4% on Dec 9
<!-- STAGE5_END -->
