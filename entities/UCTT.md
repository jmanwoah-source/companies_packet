---
ticker: UCTT
name: "Ultra Clean Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 33.41
quant_composite_score: 66.71
market_cap: 1669013533.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.64
s5_sv_pct: 52.2
s5_dtc: 2.87
s5_pc_vol: 1.707
s5_em_5d_pct: 11.0
s5_div: 0.107
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c307d5892bb897eb18da470ad1a9d10a20a245aacb573377edb667d0b204d134
---

# Ultra Clean Holdings, Inc. (UCTT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.41 / 66.71 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 34.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.615 / 0.319 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8952 / 1.0553 / 0.848 |
| Primary 0.45d Spread / OI / DTE | 70.97% / 124 / 31 |
| 25d Skew Norm / 5d Delta | 0.1468 / 0.1223 |
| 25d Call Wing (Spread / OI) | 91.53% / 521.0 |
| 25d Put Wing (Spread / OI) | 135.80% / 83.0 |
| Risk Note |  | convexity_gate: spread 71.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.64 | 52.2% | 2.87 | 1.7073 | 11.0% | 0.1072 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.43 was 181% above UCTT's recorded price of $34.60 (7 analysts)
- **[medium] `options_skew_extreme`:** UCTT 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** UCTT sentiment reads bearish (-0.50) while the share price rose 5.7% on Dec 11
<!-- STAGE5_END -->
