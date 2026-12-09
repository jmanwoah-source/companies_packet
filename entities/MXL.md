---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 8.35
quant_composite_score: 54.17
market_cap: 4222400000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 48.62
s5_dtc: 1.46
s5_pc_vol: 0.277
s5_em_5d_pct: 14.43
s5_div: 0.475
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 0f17fc89acc30ea5885f51981160f50431983a2769d922953500fd69ddfbd7f3
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.35 / 54.17 |
| Market Cap | $4.22B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.559 / 0.488 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9892 / 1.3767 / 0.719 |
| Primary 0.45d Spread / OI / DTE | 34.15% / 29 / 37 |
| 25d Skew Norm / 5d Delta | 0.1221 / N/A |
| 25d Call Wing (Spread / OI) | 14.74% / 768.0 |
| 25d Put Wing (Spread / OI) | 26.55% / 77.0 |
| Risk Note |  | convexity_gate: spread 34.1%; OI 29 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 48.62% | 1.46 | 0.2773 | 14.43% | 0.4749 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 117% above MXL's recorded price of $41.77 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 129% of volume, well above its 20-day avg of 16%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 118% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
