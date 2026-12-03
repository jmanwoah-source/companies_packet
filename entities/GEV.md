---
ticker: GEV
name: "GE Vernova Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -13.02
quant_composite_score: 43.49
market_cap: 194619693400.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 31.09
s5_sv_pct: 48.96
s5_dtc: 1.99
s5_pc_vol: 1.06
s5_em_5d_pct: 7.15
s5_div: -0.052
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 667bbb7786e5dd21336e785ed355f97666228da269bf8f78d917a647685a29e4
---

# GE Vernova Inc. (GEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.02 / 43.49 |
| Market Cap | $194.62B (Sweet Spot $2B-$80B: No) |
| Price | 735.31 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.629 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4796 / 0.7759 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 17.94% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 31.21% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.09 | 48.96% | 1.99 | 1.0596 | 7.15% | -0.052 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1145.28 sat 39% above GEV's price of $819.28 when this signal was computed (33 analysts)
- **[medium] `short_interest_spike`:** Short interest in GEV rose 28% to 9.54M shares (3.6% of float, ~2.0 days to cover)
- **[medium] `price_sentiment_divergence`:** GEV price up 2.1% with lower than average volume (2.82M vs 3.78M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
