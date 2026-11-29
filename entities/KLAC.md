---
ticker: KLAC
name: "KLA Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 49.29
quant_composite_score: 74.65
market_cap: 183535288594.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.43
s5_sv_pct: 36.56
s5_dtc: 1.5
s5_pc_vol: 0.226
s5_em_5d_pct: 11.34
s5_div: 0.18
s5_wc_mat: 0.826
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 973bdd1e5c17ccac57fb11abb5a2cbb566635c4cc22c97696fa98d1d82126588
---

# KLA Corporation (KLAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.29 / 74.65 |
| Market Cap | $183.54B (Sweet Spot $2B-$80B: No) |
| Price | 140.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.725 / 0.266 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6503 / 1.0488 / 0.620 |
| Primary 0.45d Spread / OI / DTE | 36.00% / 1068 / 48 |
| 25d Skew Norm / 5d Delta | 0.2977 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 866.0 |
| 25d Put Wing (Spread / OI) | 41.56% / 357.0 |
| Risk Note |  | convexity_gate: spread 36.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (4.50%), QTUM (0.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMAT]], [[FORM]], [[LRCX]], [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.43 | 36.56% | 1.5 | 0.2262 | 11.34% | 0.1799 | 0.826 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $218.27 sits 54% above current price $140.86 for KLAC (26 analysts)
- **[high] `options_pc_ratio_extreme`:** KLAC put/call volume ratio fell to the 1st percentile of its 1-year range (0.23): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** KLAC 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.826)
- [MODIFIED] ITEM 1A. RISK FACTORS Other than the risk factor listed below, there have been no material changes in our risk factors since our Annual Report on Form 10-K for the fiscal year ended June 30, 2026. Ref
<!-- STAGE5_END -->
