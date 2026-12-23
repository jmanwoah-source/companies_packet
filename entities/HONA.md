---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 52.31
quant_composite_score: 76.15
market_cap: 54329744707.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.49
s5_sv_pct: 48.46
s5_dtc: 3.14
s5_pc_vol: 0.208
s5_em_5d_pct: 5.09
s5_div: 0.065
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 42c4bbee4f6dc19bf88485bb76d5dc16c2848ee3db24da5a19b511162b027ef2
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.31 / 76.15 |
| Market Cap | $54.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 171.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.756 / 0.263 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4262 / 0.4220 / 1.010 |
| Primary 0.45d Spread / OI / DTE | 25.81% / 135 / 58 |
| 25d Skew Norm / 5d Delta | 0.0270 / -0.0530 |
| 25d Call Wing (Spread / OI) | 46.15% / 58.0 |
| 25d Put Wing (Spread / OI) | 37.04% / 12.0 |
| Risk Note |  | convexity_gate: spread 25.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.49 | 48.46% | 3.14 | 0.2081 | 5.09% | 0.0651 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HONA price up 2.1% with significantly lower volume (0 vs 3.86M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,936 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[high] `volume_spike_anomaly`:** HONA shows unusual volume spike: 14.71M vs 3.68M average (4.0x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
