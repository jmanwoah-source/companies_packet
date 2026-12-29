---
ticker: SLAB
name: "Silicon Laboratories Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -25.27
quant_composite_score: 37.37
market_cap: 7503110188.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 46.85
s5_dtc: 6.02
s5_pc_vol: 9.0
s5_em_5d_pct: 1.38
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: b5eafc0101ad53f425286dd12e174b0353d65882a67d7a6424075dc9e379727a
---

# Silicon Laboratories Inc. (SLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -25.27 / 37.37 |
| Market Cap | $7.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 224.75 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.378 / 0.597 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.85% | 6.02 | 9.0 | 1.38% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SLAB sentiment reads bullish (1.00) while the share price fell 0.6% on Dec 28
- **[medium] `volume_drop_anomaly`:** SLAB shows unusual volume drop: 150.16K vs 454.34K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
