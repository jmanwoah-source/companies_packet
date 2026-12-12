---
ticker: KRMN
name: "Karman Holdings Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -20.25
quant_composite_score: 39.88
market_cap: 4555183269.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.74
s5_sv_pct: 60.16
s5_dtc: 6.11
s5_pc_vol: 0.242
s5_em_5d_pct: 11.75
s5_div: 0.004
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 4667f86f45c17ec8b25c97ae30b18c91c49dda74cc1e1e3588382591aeb50166
---

# Karman Holdings Inc. (KRMN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -20.25 / 39.88 |
| Market Cap | $4.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.504 / 0.678 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7818 / 0.9424 / 0.830 |
| Primary 0.45d Spread / OI / DTE | 21.14% / 202 / 35 |
| 25d Skew Norm / 5d Delta | 0.1630 / N/A |
| 25d Call Wing (Spread / OI) | 69.23% / 179.0 |
| 25d Put Wing (Spread / OI) | 33.85% / 427.0 |
| Risk Note |  | convexity_gate: spread 21.1% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[MRCY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.74 | 60.16% | 6.11 | 0.2424 | 11.75% | 0.0045 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $65.23 was 84% above KRMN's recorded price of $35.34 (13 analysts)
- **[medium] `mention_anomaly`:** KRMN experiencing significant mention volume spike: 9 mentions (2.3σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** KRMN price up 3.7% with significantly lower volume (0 vs 2.88M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
