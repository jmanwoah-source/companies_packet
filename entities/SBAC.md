---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -2.79
quant_composite_score: 48.61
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
s5_d30: -9.54
s5_sv_pct: 78.33
s5_dtc: 3.5
s5_pc_vol: 1.286
s5_em_5d_pct: 3.99
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f88a531aca6b8bcb4550d4b467b84795d6c06303225063c0d2d2f58b60687ef2
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.79 / 48.61 |
| Market Cap | $20.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 192.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.482 / 0.506 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2979 / 0.2801 / 1.063 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0698 / 0.2295 |
| 25d Call Wing (Spread / OI) | 42.42% / 8.0 |
| 25d Put Wing (Spread / OI) | 75.86% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 78.33% | 3.5 | 1.2857 | 3.99% | None | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 50% of volume, well above its 20-day avg of 16%
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 307.34K vs 925.48K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** SBAC 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
