---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 48.1
quant_composite_score: 74.05
market_cap: 8261457444.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 35.0
s5_dtc: 2.65
s5_pc_vol: 0.088
s5_em_5d_pct: 5.98
s5_div: 0.024
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 94af7282edf8ae0001a134e44879623ebb1f37cf157847f1738fcf6a6bf7d98f
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.10 / 74.05 |
| Market Cap | $8.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.719 / 0.274 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4466 / 0.4520 / 0.988 |
| Primary 0.45d Spread / OI / DTE | 36.00% / 57 / 53 |
| 25d Skew Norm / 5d Delta | 0.1688 / 0.0580 |
| 25d Call Wing (Spread / OI) | 30.00% / 167.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 54.0 |
| Risk Note |  | convexity_gate: spread 36.0%; OI 57 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 35.0% | 2.65 | 0.0882 | 5.98% | 0.0239 | 0.0 |

### PRO Anomalies
- **[high] `short_interest_spike`:** Short interest in ESTC rose 50% to 6.77M shares (7.0% of float, ~2.7 days to cover)
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 was 30% above ESTC's recorded price of $78.16 (26 analysts)
- **[medium] `volume_drop_anomaly`:** ESTC shows unusual volume drop: 915.93K vs 2.51M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
