---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -55.61
quant_composite_score: 22.19
market_cap: 97583656023.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.5
s5_sv_pct: 52.4
s5_dtc: 2.45
s5_pc_vol: 1.117
s5_em_5d_pct: 4.33
s5_div: -0.196
s5_wc_mat: 0.136
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: fb8de7a930501364ef02025c44d4b02688266011df3912e37cc349f844bed601
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.61 / 22.19 |
| Market Cap | $97.58B (Sweet Spot $2B-$80B: No) |
| Price | 985.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.261 / 0.794 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3261 / 0.3082 / 1.058 |
| Primary 0.45d Spread / OI / DTE | 11.18% / 37 / 31 |
| 25d Skew Norm / 5d Delta | 0.1113 / 0.0374 |
| 25d Call Wing (Spread / OI) | 31.97% / 32.0 |
| 25d Put Wing (Spread / OI) | 31.52% / 18.0 |
| Risk Note |  | convexity_gate: OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.5 | 52.4% | 2.45 | 1.1167 | 4.33% | -0.1963 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1230.44 was 25% above EQIX's recorded price of $978.43 (32 analysts)
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 3.7% on Dec 10
<!-- STAGE5_END -->
