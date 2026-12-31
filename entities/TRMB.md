---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -53.33
quant_composite_score: 23.33
market_cap: 13362574528.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 57.74
s5_dtc: 3.96
s5_pc_vol: 0.206
s5_em_5d_pct: 5.09
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 1ca55fb91c48a455302de4e308314cfd54178dd265084eef94579aa396530a39
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.33 / 23.33 |
| Market Cap | $13.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 58.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.251 / 0.756 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3635 / 0.3429 / 1.060 |
| Primary 0.45d Spread / OI / DTE | 102.44% / 992 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 117.95% / 25.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 102.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 57.74% | 3.96 | 0.2059 | 5.09% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.64 was 30% above TRMB's recorded price of $57.08 (11 analysts)
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** TRMB shows unusual volume drop: 1.39M vs 3.04M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
