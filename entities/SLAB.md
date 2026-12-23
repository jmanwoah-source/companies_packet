---
ticker: SLAB
name: "Silicon Laboratories Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -19.17
quant_composite_score: 40.41
market_cap: 7539499020.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.65
s5_sv_pct: 27.27
s5_dtc: 4.86
s5_pc_vol: 0.256
s5_em_5d_pct: 2.0
s5_div: 0.35
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 61bf94fb9c60a57ce4680f09b3662c867eaa21aaae1c642a75b841102ad5a470
---

# Silicon Laboratories Inc. (SLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.17 / 40.41 |
| Market Cap | $7.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 225.84 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.394 / 0.559 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.65 | 27.27% | 4.86 | 0.2562 | 2.0% | 0.35 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SLAB surged to 46% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
