---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -86.65
quant_composite_score: 6.68
market_cap: 13386838098.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.5
s5_sv_pct: 66.17
s5_dtc: 2.85
s5_pc_vol: 0.336
s5_em_5d_pct: 11.0
s5_div: 0.47
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: 922d4ddccefc4181af56fcb873e4125e32ee1a854153deb7370ab49bebcedf6a
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.65 / 6.68 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.084 / 1.205 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6190 / 1.4003 / 0.442 |
| Primary 0.45d Spread / OI / DTE | 75.00% / 52 / 28 |
| 25d Skew Norm / 5d Delta | 0.1717 / N/A |
| 25d Call Wing (Spread / OI) | 107.69% / 71.0 |
| 25d Put Wing (Spread / OI) | 89.66% / 3.0 |
| Risk Note |  | convexity_gate: spread 75.0%; OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.5 | 66.17% | 2.85 | 0.3362 | 11.0% | 0.4702 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 31% above SITM's recorded price of $176.80 (12 analysts)
- **[medium] `price_sentiment_divergence`:** SITM price up 13.9% with significantly lower volume (0 vs 1.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
