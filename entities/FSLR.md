---
ticker: FSLR
name: "First Solar, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -64.44
quant_composite_score: 17.78
market_cap: 16085606460.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.78
s5_sv_pct: 64.77
s5_dtc: 2.65
s5_pc_vol: 0.344
s5_em_5d_pct: 7.7
s5_div: 0.329
s5_wc_mat: 0.337
s5_updated: "2026-12-08"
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
wiki_state_hash: 49280d951cf6266ba6b9742eecc85e2a05d5d0b2ae360c12c3e1366ecd46aabe
---

# First Solar, Inc. (FSLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.44 / 17.78 |
| Market Cap | $16.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 149.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.188 / 0.839 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5536 / 0.6002 / 0.922 |
| Primary 0.45d Spread / OI / DTE | 30.77% / 2495 / 38 |
| 25d Skew Norm / 5d Delta | 0.0704 / 0.0336 |
| 25d Call Wing (Spread / OI) | 45.16% / 1451.0 |
| 25d Put Wing (Spread / OI) | 25.29% / 4584.0 |
| Risk Note |  | convexity_gate: spread 30.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.14%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.78 | 64.77% | 2.65 | 0.3444 | 7.7% | 0.3287 | 0.337 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $250.67 was 70% above FSLR's recorded price of $147.14 (30 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FSLR surged to 138% of volume, well above its 20-day avg of 26%
- **[medium] `sentiment_price_divergence`:** FSLR sentiment reads bullish (0.60) while the share price fell 2.3% on Dec 4
<!-- STAGE5_END -->
