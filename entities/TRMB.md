---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -46.9
quant_composite_score: 26.55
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
s5_d30: -4.01
s5_sv_pct: 65.14
s5_dtc: 3.3
s5_pc_vol: 0.08
s5_em_5d_pct: 4.88
s5_div: -0.224
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: dea142ba9e20aeca1552483d7ccda8523fcb2510be2d7dafab78fac2c8aaf79a
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.90 / 26.55 |
| Market Cap | $12.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 52.90 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.285 / 0.718 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 620.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.31%), GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 65.14% | 3.3 | 0.08 | 4.88% | -0.2239 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 39% above TRMB's recorded price of $53.30 (11 analysts)
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
