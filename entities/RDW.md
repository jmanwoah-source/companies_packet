---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -44.88
quant_composite_score: 27.56
market_cap: 1581384080.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.07
s5_sv_pct: 50.66
s5_dtc: 4.09
s5_pc_vol: 1.809
s5_em_5d_pct: 11.34
s5_div: 0.132
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: e3eae293ea5eb03c3c32b310f6412879be533f2ccbdd225692eec5ac21c1dd50
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.88 / 27.56 |
| Market Cap | $1.58B (Sweet Spot $2B-$80B: No) |
| Price | 6.32 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.295 / 0.706 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 85.71% / 1168.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 459.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (6.51%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.07 | 50.66% | 4.09 | 1.809 | 11.34% | 0.1316 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.33 was 86% above RDW's recorded price of $6.07 (12 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 30
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 35% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
