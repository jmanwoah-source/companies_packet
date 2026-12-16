---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -51.31
quant_composite_score: 24.35
market_cap: 12126954753.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 50.25
s5_dtc: 3.3
s5_pc_vol: 0.389
s5_em_5d_pct: 5.5
s5_div: -0.054
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 2ab0a9df0e3624c416710a6921e218407e7c91a13e39aeb66092d23c2a6a3550
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.31 / 24.35 |
| Market Cap | $12.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 52.90 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.261 / 0.743 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 30 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 42.86% / 1770.0 |
| 25d Put Wing (Spread / OI) | 162.79% / 363.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%), GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 50.25% | 3.3 | 0.3889 | 5.5% | -0.0541 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 43% above TRMB's recorded price of $51.60 (11 analysts)
- **[high] `mentions_3std_deviation`:** TRMB Mentions is significantly above, 5.6 standard deviations above baseline (current: 64.00, baseline: 13.62)
- **[medium] `mention_anomaly`:** TRMB experiencing significant mention volume spike: 64 mentions (3.8σ above its recent baseline)
<!-- STAGE5_END -->
