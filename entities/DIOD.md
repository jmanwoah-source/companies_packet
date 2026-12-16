---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 17.89
quant_composite_score: 58.94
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
s5_d30: 28.18
s5_sv_pct: 56.44
s5_dtc: 4.43
s5_pc_vol: 4.773
s5_em_5d_pct: 10.03
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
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
wiki_state_hash: 5807a482903fe8ca56234cdd61c1cd5856faaf9fac4be891916a0de819b6d90c
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.89 / 58.94 |
| Market Cap | $3.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.620 / 0.467 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6889 / 0.9995 / 0.689 |
| Primary 0.45d Spread / OI / DTE | 88.89% / 0 / 30 |
| 25d Skew Norm / 5d Delta | 0.0935 / -0.0689 |
| 25d Call Wing (Spread / OI) | 169.23% / 0.0 |
| 25d Put Wing (Spread / OI) | 124.75% / 8.0 |
| Risk Note |  | convexity_gate: spread 88.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.18 | 56.44% | 4.43 | 4.7727 | 10.03% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 51% above DIOD's recorded price of $75.83 (6 analysts)
- **[medium] `sentiment_price_divergence`:** DIOD sentiment reads bullish (1.00) while the share price fell 3.2% on Dec 14
- **[medium] `price_sentiment_divergence`:** DIOD price down 3.2% with significantly lower volume (0 vs 484.87K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
