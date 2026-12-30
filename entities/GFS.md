---
ticker: GFS
name: "GLOBALFOUNDRIES Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.81
quant_composite_score: 64.4
market_cap: 20665966426.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 26.02
s5_dtc: 2.63
s5_pc_vol: 0.232
s5_em_5d_pct: 7.56
s5_div: 0.179
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 3a21c1453dadbd731b6670dbb5fc0ccb92c0814532ce35b37514da3d4539557b
---

# GLOBALFOUNDRIES Inc. (GFS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.81 / 64.40 |
| Market Cap | $20.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 37.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.591 / 0.339 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5959 / 0.6367 / 0.936 |
| Primary 0.45d Spread / OI / DTE | 29.70% / 139 / 51 |
| 25d Skew Norm / 5d Delta | -0.0111 / -0.0267 |
| 25d Call Wing (Spread / OI) | 34.15% / 322.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 1212.0 |
| Risk Note |  | convexity_gate: spread 29.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[INTC]], [[TSEM]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 26.02% | 2.63 | 0.2318 | 7.56% | 0.1791 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.73 was 65% above GFS's recorded price of $37.99 (22 analysts)
- **[medium] `options_skew_extreme`:** GFS 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** GFS price down 2.7% with significantly lower volume (0 vs 3.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
