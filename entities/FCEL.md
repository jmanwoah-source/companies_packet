---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -69.4
quant_composite_score: 15.3
market_cap: 822728677.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 42.5
s5_sv_pct: 57.04
s5_dtc: 4.4
s5_pc_vol: 0.354
s5_em_5d_pct: 17.39
s5_div: 0.082
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1c2a3c020f0912c0cdece0ce8daba9480125f3d22d05b12c9c98c5cdaba1da62
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.40 / 15.30 |
| Market Cap | $822.7M (Sweet Spot $2B-$80B: No) |
| Price | 10.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.292 / 1.019 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.2150 / 1.4734 / 0.825 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 3295 / 39 |
| 25d Skew Norm / 5d Delta | -0.1137 / -0.0656 |
| 25d Call Wing (Spread / OI) | 94.74% / 597.0 |
| 25d Put Wing (Spread / OI) | 62.07% / 591.0 |
| Risk Note |  | convexity_gate: spread 22.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 10, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 42.5 | 57.04% | 4.4 | 0.3538 | 17.39% | 0.082 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** FCEL sentiment reads bullish (0.75) while the share price fell 5.4% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 105% above FCEL's recorded price of $10.29 (10 analysts)
- **[medium] `volume_spike_anomaly`:** FCEL shows unusual volume spike: 11.75M vs 5.85M average (2.0x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
