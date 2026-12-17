---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -47.63
quant_composite_score: 26.18
market_cap: 84692868000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.7
s5_sv_pct: 48.32
s5_dtc: 3.77
s5_pc_vol: 0.179
s5_em_5d_pct: 5.02
s5_div: 0.205
s5_wc_mat: 0.123
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: dcc743ffd9e2b0b60a7487d691c12cb6fac58e590aa98e9988738a0867c0068d
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.63 / 26.18 |
| Market Cap | $84.69B (Sweet Spot $2B-$80B: No) |
| Price | 154.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.347 / 0.788 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3203 / 0.4479 / 0.715 |
| Primary 0.45d Spread / OI / DTE | 62.50% / 354 / 43 |
| 25d Skew Norm / 5d Delta | 0.0933 / -0.0135 |
| 25d Call Wing (Spread / OI) | 190.24% / 1.0 |
| 25d Put Wing (Spread / OI) | 109.49% / 2.0 |
| Risk Note |  | convexity_gate: spread 62.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.7 | 48.32% | 3.77 | 0.1794 | 5.02% | 0.2047 | 0.123 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price up 4.4% with significantly lower volume (0 vs 3.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 2.6% with significantly lower volume (0 vs 3.03M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
