---
ticker: OSIS
name: "OSI Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 38.72
quant_composite_score: 69.36
market_cap: 3051113518.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.12
s5_sv_pct: 51.34
s5_dtc: 10.17
s5_pc_vol: 1.333
s5_em_5d_pct: 4.88
s5_div: 0.0
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c94da9da24ad55fff2b004fdde905b5d95dbd38f9a2388926023a90485f59cda
---

# OSI Systems, Inc. (OSIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.72 / 69.36 |
| Market Cap | $3.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 193.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.689 / 0.341 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4177 / 0.3863 / 1.081 |
| Primary 0.45d Spread / OI / DTE | 43.27% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.0491 / -0.0746 |
| 25d Call Wing (Spread / OI) | 82.35% / 0.0 |
| 25d Put Wing (Spread / OI) | 72.41% / 0.0 |
| Risk Note |  | convexity_gate: spread 43.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (0.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.12 | 51.34% | 10.17 | 1.3333 | 4.88% | 0.0 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $271.14 was 42% above OSIS's recorded price of $189.81 (7 analysts)
- **[medium] `sentiment_price_divergence`:** OSIS sentiment reads bullish (0.29) while the share price fell 3.7% on Dec 22
- **[medium] `options_skew_extreme`:** OSIS 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
