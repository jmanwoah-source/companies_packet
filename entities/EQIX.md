---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -53.13
quant_composite_score: 23.44
market_cap: 97583656023.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 50.08
s5_dtc: 2.45
s5_pc_vol: 0.388
s5_em_5d_pct: 4.26
s5_div: -0.25
s5_wc_mat: 0.136
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 7d1aeb0852dd42ac0443dc2d3c516d611c1bb3c0e76f0f76bec1caf20ecc78db
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.13 / 23.44 |
| Market Cap | $97.58B (Sweet Spot $2B-$80B: No) |
| Price | 985.81 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.276 / 0.779 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3217 / 0.3121 / 1.031 |
| Primary 0.45d Spread / OI / DTE | 21.20% / 34 / 32 |
| 25d Skew Norm / 5d Delta | 0.0569 / -0.0672 |
| 25d Call Wing (Spread / OI) | 56.07% / 39.0 |
| 25d Put Wing (Spread / OI) | 41.43% / 1.0 |
| Risk Note |  | convexity_gate: spread 21.2%; OI 34 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 50.08% | 2.45 | 0.3884 | 4.26% | -0.2503 | 0.136 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $1231.97 was 25% above EQIX's recorded price of $978.38 (32 analysts)
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 3.7% on Dec 10
<!-- STAGE5_END -->
