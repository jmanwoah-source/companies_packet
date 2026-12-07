---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -23.16
quant_composite_score: 38.42
market_cap: 24396000000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.71
s5_sv_pct: 46.22
s5_dtc: 1.72
s5_pc_vol: 0.646
s5_em_5d_pct: 15.12
s5_div: 0.016
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a011ffcb5b3252a01e508c55aafc132d82001937d312b157dd2c88c6574e2e5b
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.16 / 38.42 |
| Market Cap | $24.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.718 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1238 / 1.7159 / 0.655 |
| Primary 0.45d Spread / OI / DTE | 18.94% / 14 / 46 |
| 25d Skew Norm / 5d Delta | 0.0717 / 0.0287 |
| 25d Call Wing (Spread / OI) | 20.99% / 8.0 |
| 25d Put Wing (Spread / OI) | 13.75% / 86.0 |
| Risk Note |  | convexity_gate: spread 18.9%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.71 | 46.22% | 1.72 | 0.6465 | 15.12% | 0.0164 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $226.62 was 122% above NBIS's recorded price of $101.65 (21 analysts)
- **[high] `analyst_called_it`:** NBIS rose 35.1% over the 5 sessions to Dec 3. BNP Paribas raised its price target to $399 on Sep 24, 62 days before the move began. Of the 6 firms that published a price target on NBIS in the 90 days before the move, 1 had revised upward, 2 had revised downward and 3 left targets unchanged.
- **[medium] `options_pc_ratio_extreme`:** NBIS put/call volume ratio fell to the 5th percentile of its 1-year range (0.51): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
