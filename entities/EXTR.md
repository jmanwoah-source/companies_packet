---
ticker: EXTR
name: "Extreme Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -16.5
quant_composite_score: 41.75
market_cap: 3765181700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 11.62
s5_sv_pct: 46.81
s5_dtc: 1.82
s5_pc_vol: 0.0
s5_em_5d_pct: 8.52
s5_div: 0.405
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: cf92c734258b13dd7e69d9ec350850069668b07879870316cd1d6d2eee8e6bf8
---

# Extreme Networks, Inc. (EXTR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.50 / 41.75 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.403 / 0.545 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5761 / 0.6321 / 0.911 |
| Primary 0.45d Spread / OI / DTE | 107.25% / 10 / 38 |
| 25d Skew Norm / 5d Delta | 0.2559 / N/A |
| 25d Call Wing (Spread / OI) | 104.00% / 5.0 |
| 25d Put Wing (Spread / OI) | 193.65% / 0.0 |
| Risk Note |  | convexity_gate: spread 107.2%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.62 | 46.81% | 1.82 | 0.0 | 8.52% | 0.4045 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EXTR surged to 181% of volume, well above its 20-day avg of 17%
- **[medium] `options_pc_ratio_extreme`:** EXTR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** EXTR price down 2.6% with significantly lower volume (0 vs 1.32M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
