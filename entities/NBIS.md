---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -8.8
quant_composite_score: 45.6
market_cap: 21470400000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.18
s5_sv_pct: 52.65
s5_dtc: 1.72
s5_pc_vol: 0.508
s5_em_5d_pct: 14.36
s5_div: 0.062
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: ebc2af08308a3ae915fa1d75c7a90ea9301837dee5ca0eb3ae8a5b3dd4a13b38
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.80 / 45.60 |
| Market Cap | $21.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 89.46 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.450 / 0.525 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.61%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.18 | 52.65% | 1.72 | 0.5083 | 14.36% | 0.0624 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.60 sits 123% above current price $103.64 for NBIS (20 analysts)
- **[medium] `options_pc_ratio_extreme`:** NBIS put/call volume ratio fell to the 5th percentile of its 1-year range (0.51): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** NBIS price up 8.7% with lower than average volume (29.17M vs 38.37M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
