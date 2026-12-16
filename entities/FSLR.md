---
ticker: FSLR
name: "First Solar, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -63.5
quant_composite_score: 18.25
market_cap: 15537453360.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.75
s5_sv_pct: 73.49
s5_dtc: 3.96
s5_pc_vol: 0.177
s5_em_5d_pct: 7.29
s5_div: -0.094
s5_wc_mat: 0.337
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 0e358a350fe18738294878ccf8a6d47bf4536476c07cd3e725d7c7fbc3d928e6
---

# First Solar, Inc. (FSLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -63.50 / 18.25 |
| Market Cap | $15.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 144.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.317 / 0.954 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5095 / 0.5734 / 0.888 |
| Primary 0.45d Spread / OI / DTE | 22.57% / 884 / 30 |
| 25d Skew Norm / 5d Delta | -0.0261 / -0.0840 |
| 25d Call Wing (Spread / OI) | 51.33% / 6134.0 |
| 25d Put Wing (Spread / OI) | 27.85% / 4493.0 |
| Risk Note |  | convexity_gate: spread 22.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.22%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.75 | 73.49% | 3.96 | 0.1775 | 7.29% | -0.0943 | 0.337 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $242.27 was 75% above FSLR's recorded price of $138.19 (30 analysts)
- **[medium] `options_pc_ratio_extreme`:** FSLR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** FSLR price down 3.6% with significantly lower volume (0 vs 2.36M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
