---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 2.61
quant_composite_score: 51.31
market_cap: 4853940000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.72
s5_sv_pct: 47.65
s5_dtc: 2.21
s5_pc_vol: 0.23
s5_em_5d_pct: 12.3
s5_div: 0.218
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d62a244ead319429aacb24f3cafa3559b35f69b60d9ea9599bdbc46db6495b9d
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.61 / 51.31 |
| Market Cap | $4.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 53.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.605 / 0.582 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9571 / 1.2125 / 0.789 |
| Primary 0.45d Spread / OI / DTE | 21.82% / 39 / 58 |
| 25d Skew Norm / 5d Delta | 0.0437 / -0.0589 |
| 25d Call Wing (Spread / OI) | 66.67% / 28.0 |
| 25d Put Wing (Spread / OI) | 34.67% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.8%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.13%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.72 | 47.65% | 2.21 | 0.23 | 12.3% | 0.2185 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.09 was 83% above MXL's recorded price of $48.47 (11 analysts)
- **[medium] `sentisense_score_3std_deviation`:** MXL SentiSense Score is significantly below, 3.2 standard deviations below baseline (current: -34.71, baseline: 10.80)
- **[medium] `price_sentiment_divergence`:** MXL price down 8.3% with significantly lower volume (0 vs 1.64M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
