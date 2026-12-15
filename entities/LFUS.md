---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 20.18
quant_composite_score: 60.09
market_cap: 9359411505.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 36.23
s5_dtc: 5.77
s5_pc_vol: 5.5
s5_em_5d_pct: 6.6
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 386cc9e1358747c87bba22366ccacbb37b72f44f58c793187dc51c045f78ba62
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.18 / 60.09 |
| Market Cap | $9.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 368.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.637 / 0.464 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4748 / 0.6250 / 0.760 |
| Primary 0.45d Spread / OI / DTE | 23.34% / 0 / 31 |
| 25d Skew Norm / 5d Delta | 0.1055 / -0.0184 |
| 25d Call Wing (Spread / OI) | 74.19% / 2.0 |
| 25d Put Wing (Spread / OI) | 49.10% / 35.0 |
| Risk Note |  | convexity_gate: spread 23.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 36.23% | 5.77 | 5.5 | 6.6% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.00 was 31% above LFUS's recorded price of $362.00 (6 analysts)
- **[medium] `price_sentiment_divergence`:** LFUS price down 4.9% with lower than average volume (155.99K vs 207.16K average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** LFUS sentiment reads bullish (1.00) while the share price fell 4.9% on Dec 9
<!-- STAGE5_END -->
