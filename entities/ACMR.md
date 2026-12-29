---
ticker: ACMR
name: "ACM Research, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 21.43
quant_composite_score: 60.72
market_cap: 2379058017.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -36.16
s5_sv_pct: 36.61
s5_dtc: 3.09
s5_pc_vol: 1.005
s5_em_5d_pct: 10.58
s5_div: 0.163
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 9e617f09dfe6f9f33ba11d95ff2c91eb748d413d1174c8e15b81c25d2d276b53
---

# ACM Research, Inc. (ACMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.43 / 60.72 |
| Market Cap | $2.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.580 / 0.395 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7569 / 0.7445 / 1.017 |
| Primary 0.45d Spread / OI / DTE | 34.86% / 298 / 52 |
| 25d Skew Norm / 5d Delta | 0.0543 / 0.0356 |
| 25d Call Wing (Spread / OI) | 55.74% / 40.0 |
| 25d Put Wing (Spread / OI) | 53.97% / 30.0 |
| Risk Note |  | convexity_gate: spread 34.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[AEHR]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -36.16 | 36.61% | 3.09 | 1.0053 | 10.58% | 0.1633 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.10 was 150% above ACMR's recorded price of $37.20 (10 analysts)
- **[medium] `sentiment_price_divergence`:** ACMR sentiment reads bearish (-0.80) while the share price rose 1.7% on Dec 28
- **[high] `options_pc_ratio_extreme`:** ACMR put/call volume ratio reached the 99th percentile of its 1-year range (2.61): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
