---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 10.7
quant_composite_score: 55.35
market_cap: 3558682595.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 46.97
s5_dtc: 4.43
s5_pc_vol: 0.984
s5_em_5d_pct: 10.45
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: e804d1df36c08072bd8b3f2567854fa9abc4adafdd984a126205a0502d0b0232
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.70 / 55.35 |
| Market Cap | $3.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.558 / 0.467 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7465 / 1.0089 / 0.740 |
| Primary 0.45d Spread / OI / DTE | 44.90% / 504 / 31 |
| 25d Skew Norm / 5d Delta | -0.1428 / -0.1635 |
| 25d Call Wing (Spread / OI) | 129.41% / 9.0 |
| 25d Put Wing (Spread / OI) | 78.79% / 8.0 |
| Risk Note |  | convexity_gate: spread 44.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 46.97% | 4.43 | 0.9844 | 10.45% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 52% above DIOD's recorded price of $75.35 (6 analysts)
- **[medium] `sentiment_price_divergence`:** DIOD sentiment reads bullish (1.00) while the share price fell 3.2% on Dec 14
- **[medium] `price_sentiment_divergence`:** DIOD price down 3.2% with significantly lower volume (0 vs 484.87K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
