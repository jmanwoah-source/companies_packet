---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -74.33
quant_composite_score: 12.84
market_cap: 61534705033.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.19
s5_sv_pct: 25.87
s5_dtc: 2.58
s5_pc_vol: 0.987
s5_em_5d_pct: 4.68
s5_div: -0.223
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f37b7e74ad3c9c2c3402d75effe3d6c3b6f4dfc625cb8a5d42f26edb55da2637
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.33 / 12.84 |
| Market Cap | $61.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 1.038 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3226 / 0.3960 / 0.815 |
| Primary 0.45d Spread / OI / DTE | 22.73% / 117 / 32 |
| 25d Skew Norm / 5d Delta | 0.1534 / -0.1241 |
| 25d Call Wing (Spread / OI) | 33.96% / 276.0 |
| 25d Put Wing (Spread / OI) | 25.74% / 296.0 |
| Risk Note |  | convexity_gate: spread 22.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.19 | 25.87% | 2.58 | 0.9868 | 4.68% | -0.2226 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** DLR 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.39 was 36% above DLR's recorded price of $162.65 (33 analysts)
- **[medium] `options_skew_extreme`:** DLR 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
