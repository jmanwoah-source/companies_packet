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
s5_d30: 0.86
s5_sv_pct: 50.01
s5_dtc: 3.5
s5_pc_vol: 7.182
s5_em_5d_pct: 4.13
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: dad7589d8ac05ae10d82bbc4c23b1765f7fcfaa57c7ce95ae0631ae2b37de5dd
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
| IV 45d / RV 20d / Vol Ratio | 0.3069 / 0.2800 / 1.096 |
| Primary 0.45d Spread / OI / DTE | 65.62% / 0 / 52 |
| 25d Skew Norm / 5d Delta | -0.0293 / -0.0991 |
| 25d Call Wing (Spread / OI) | 108.91% / 11.0 |
| 25d Put Wing (Spread / OI) | 122.69% / 7.0 |
| Risk Note |  | convexity_gate: spread 65.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.86 | 50.01% | 3.5 | 7.1818 | 4.13% | None | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 95th percentile of its 1-year range (7.18): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 50% of volume, well above its 20-day avg of 16%
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 430.04K vs 900.34K average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
