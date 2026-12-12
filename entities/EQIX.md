---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -56.62
quant_composite_score: 21.69
market_cap: 97583656023.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -32.51
s5_sv_pct: 37.37
s5_dtc: 2.45
s5_pc_vol: 0.99
s5_em_5d_pct: 4.54
s5_div: -0.157
s5_wc_mat: 0.136
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: ec2c6bb1ec9d7ef9dbad6f113c0ef009b414e1ce92e7e661d6e87e1a8adbd4b2
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.62 / 21.69 |
| Market Cap | $97.58B (Sweet Spot $2B-$80B: No) |
| Price | 985.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.234 / 0.779 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3130 / 0.3109 / 1.007 |
| Primary 0.45d Spread / OI / DTE | 14.66% / 22 / 35 |
| 25d Skew Norm / 5d Delta | 0.0834 / N/A |
| 25d Call Wing (Spread / OI) | 65.56% / 2.0 |
| 25d Put Wing (Spread / OI) | 41.21% / 7.0 |
| Risk Note |  | convexity_gate: OI 22 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -32.51 | 37.37% | 2.45 | 0.99 | 4.54% | -0.1571 | 0.136 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1231.97 was 25% above EQIX's recorded price of $978.38 (32 analysts)
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 3.7% on Dec 10
<!-- STAGE5_END -->
