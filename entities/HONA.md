---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 60.06
quant_composite_score: 80.03
market_cap: 52284889404.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.08
s5_sv_pct: 49.98
s5_dtc: 3.14
s5_pc_vol: 1.26
s5_em_5d_pct: 5.98
s5_div: 0.552
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 03e3e0c7cd05020222567ecdf5b41cebccf914582593b06c44b85792e0466a94
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.06 / 80.03 |
| Market Cap | $52.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.815 / 0.225 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4260 / 0.4574 / 0.931 |
| Primary 0.45d Spread / OI / DTE | 56.76% / 65 / 35 |
| 25d Skew Norm / 5d Delta | -0.0204 / N/A |
| 25d Call Wing (Spread / OI) | 118.64% / 347.0 |
| 25d Put Wing (Spread / OI) | 96.30% / 221.0 |
| Risk Note |  | convexity_gate: spread 56.8%; OI 65 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.08 | 49.98% | 3.14 | 1.2603 | 5.98% | 0.5517 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bullish (1.00) while the share price fell 4.5% on Dec 10
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,938 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** HONA price down 4.5% with significantly lower volume (0 vs 2.87M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
