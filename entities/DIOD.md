---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 18.05
quant_composite_score: 59.03
market_cap: 3892751810.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.08
s5_sv_pct: 51.12
s5_dtc: 4.43
s5_pc_vol: 0.975
s5_em_5d_pct: 9.14
s5_div: null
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
wiki_state_hash: af34e2525dd911be7a24d36dfdaf62cca54fd3fe5c6418237c342fb5c3d499b1
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.05 / 59.03 |
| Market Cap | $3.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.640 / 0.485 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6141 / 0.8945 / 0.687 |
| Primary 0.45d Spread / OI / DTE | 44.66% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.1467 / 0.0802 |
| 25d Call Wing (Spread / OI) | 114.75% / 5.0 |
| 25d Put Wing (Spread / OI) | 78.48% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.08 | 51.12% | 4.43 | 0.9745 | 9.14% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 43% above DIOD's recorded price of $80.42 (6 analysts)
- **[medium] `price_sentiment_divergence`:** DIOD price down 5.7% with lower than average volume (320.05K vs 521.16K average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** DIOD price up 7.7% with significantly lower volume (0 vs 464.87K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
