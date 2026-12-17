---
ticker: FSLR
name: "First Solar, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -52.8
quant_composite_score: 23.6
market_cap: 15537453360.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.58
s5_sv_pct: 46.43
s5_dtc: 3.96
s5_pc_vol: 0.731
s5_em_5d_pct: 7.42
s5_div: -0.048
s5_wc_mat: 0.337
s5_updated: "2026-12-17"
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
wiki_state_hash: e52cb3a55fe1ce9b48aac29acf929151ad505c242185b366857678563c57ca17
---

# First Solar, Inc. (FSLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.80 / 23.60 |
| Market Cap | $15.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 144.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.758 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4922 / 0.5452 / 0.903 |
| Primary 0.45d Spread / OI / DTE | 43.77% / 2 / 43 |
| 25d Skew Norm / 5d Delta | 0.0908 / 0.0329 |
| 25d Call Wing (Spread / OI) | 89.23% / 1.0 |
| 25d Put Wing (Spread / OI) | 54.17% / 1.0 |
| Risk Note |  | convexity_gate: spread 43.8%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.22%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.58 | 46.43% | 3.96 | 0.7313 | 7.42% | -0.0479 | 0.337 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $241.24 was 71% above FSLR's recorded price of $140.54 (30 analysts)
- **[medium] `sentiment_price_divergence`:** FSLR sentiment reads bearish (-0.75) while the share price rose 1.7% on Dec 16
- **[medium] `options_pc_ratio_extreme`:** FSLR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
