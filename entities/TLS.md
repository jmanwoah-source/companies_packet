---
ticker: TLS
name: "Telos Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 6.16
quant_composite_score: 53.08
market_cap: 850041480.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 46.62
s5_dtc: 1.64
s5_pc_vol: 0.027
s5_em_5d_pct: 11.75
s5_div: 0.0
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 534dfa05a8cf207abfa12a4b60031d36ae9369ad1fdea4bb9ae6864d3a58e2ab
---

# Telos Corporation (TLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 6.16 / 53.08 |
| Market Cap | $850.0M (Sweet Spot $2B-$80B: No) |
| Price | 11.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.361 / 0.309 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8011 / 0.6154 / 1.302 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 41 / 28 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 183.33% / 3.0 |
| Risk Note |  | convexity_gate: spread 22.2%; OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.94%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CACI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.62% | 1.64 | 0.0271 | 11.75% | 0.0 | 0.0 |

### PRO Anomalies
- **[medium] `mentions_3std_deviation`:** TLS Mentions is significantly above, 3.4 standard deviations above baseline (current: 3.00, baseline: 1.38)
- **[medium] `price_sentiment_divergence`:** TLS price up 2.4% with significantly lower volume (0 vs 1.35M average, 0.0x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** TLS experiencing significant mention volume spike: 3 mentions (2.2σ above its recent baseline)
<!-- STAGE5_END -->
