---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -64.48
quant_composite_score: 17.76
market_cap: 14354757879.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.13
s5_sv_pct: 67.31
s5_dtc: 3.38
s5_pc_vol: 0.866
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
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
wiki_state_hash: f3348aec1784a06140c2d69c60142e8e2832af0a95fb17651e15b70078aadbe8
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.48 / 17.76 |
| Market Cap | $14.35B (Sweet Spot $2B-$80B: Yes) |
| Price | 158.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.226 / 0.877 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9217 / 0.9748 / 0.946 |
| Primary 0.45d Spread / OI / DTE | 62.54% / 105 / 50 |
| 25d Skew Norm / 5d Delta | 0.0539 / N/A |
| 25d Call Wing (Spread / OI) | 121.99% / 26.0 |
| 25d Put Wing (Spread / OI) | 82.47% / 51.0 |
| Risk Note |  | convexity_gate: spread 62.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.13 | 67.31% | 3.38 | 0.8655 | 10.65% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 54% above SITM's recorded price of $151.20 (12 analysts)
- **[medium] `mention_anomaly`:** SITM experiencing significant mention volume spike: 27 mentions (2.4σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** SITM price down 5.2% with significantly lower volume (0 vs 1.26M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
