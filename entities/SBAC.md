---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 20.02
quant_composite_score: 60.01
market_cap: 20109699960.0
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
s5_sv_pct: 78.33
s5_dtc: 3.5
s5_pc_vol: 1.286
s5_em_5d_pct: 3.99
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c16e804a4ce36f8031aecb0c51f827b24020f8ac00fd72358a0743a76a8fc7d5
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.02 / 60.01 |
| Market Cap | $20.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 192.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.608 / 0.435 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3129 / 0.2832 / 1.105 |
| Primary 0.45d Spread / OI / DTE | 51.50% / 0 / 53 |
| 25d Skew Norm / 5d Delta | -0.0422 / -0.0326 |
| 25d Call Wing (Spread / OI) | 78.26% / 9.0 |
| 25d Put Wing (Spread / OI) | 115.33% / 0.0 |
| Risk Note |  | convexity_gate: spread 51.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 78.33% | 3.5 | 1.2857 | 3.99% | None | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 50% of volume, well above its 20-day avg of 16%
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 307.34K vs 925.48K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** SBAC 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
