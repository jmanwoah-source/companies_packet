---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -59.85
quant_composite_score: 20.08
market_cap: 2557218600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 49.47
s5_dtc: 6.78
s5_pc_vol: 0.324
s5_em_5d_pct: 10.72
s5_div: -0.032
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ea0933ccdb8e5da7d16198997242f7148e829031eb4115db0b7ce908512f1c76
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.85 / 20.08 |
| Market Cap | $2.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.309 / 0.897 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7101 / 0.9038 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 42.25% / 14 / 43 |
| 25d Skew Norm / 5d Delta | -0.0144 / N/A |
| 25d Call Wing (Spread / OI) | 82.35% / 4.0 |
| 25d Put Wing (Spread / OI) | 43.75% / 33.0 |
| Risk Note |  | convexity_gate: spread 42.3%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -7, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (3.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 49.47% | 6.78 | 0.3237 | 10.72% | -0.0315 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.14 was 155% above UEC's recorded price of $5.15 (11 analysts)
- **[medium] `sentiment_price_divergence`:** UEC sentiment reads bullish (0.11) while the share price fell 3.7% on Dec 15
- **[medium] `options_skew_extreme`:** UEC 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
