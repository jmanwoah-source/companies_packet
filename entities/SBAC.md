---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 14.99
quant_composite_score: 57.5
market_cap: 20109699960.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.49
s5_sv_pct: 54.99
s5_dtc: 3.5
s5_pc_vol: 0.472
s5_em_5d_pct: 3.99
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: da654beb7fb687c7d2611c557db68233e18497f8a008ce9ec4e9bfad7fd0c862
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.99 / 57.50 |
| Market Cap | $20.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 192.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.574 / 0.446 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3242 / 0.2921 / 1.110 |
| Primary 0.45d Spread / OI / DTE | 65.62% / 3 / 51 |
| 25d Skew Norm / 5d Delta | -0.0901 / -0.1599 |
| 25d Call Wing (Spread / OI) | 130.16% / 6.0 |
| 25d Put Wing (Spread / OI) | 111.76% / 8.0 |
| Risk Note |  | convexity_gate: spread 65.6%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.49 | 54.99% | 3.5 | 0.4722 | 3.99% | None | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 410.89K vs 889.73K average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 95th percentile of its 1-year range (7.18): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 50% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
