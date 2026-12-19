---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -18.7
quant_composite_score: 40.65
market_cap: 4853940000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 57.65
s5_dtc: 2.21
s5_pc_vol: 0.674
s5_em_5d_pct: 13.06
s5_div: -0.051
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 631de8be0ac33f5c44cfc7cb718fecbbf27af74d520ca5bd806e261808a412f2
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.70 / 40.65 |
| Market Cap | $4.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 53.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.450 / 0.610 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8652 / 1.4694 / 0.589 |
| Primary 0.45d Spread / OI / DTE | 22.73% / 696 / 28 |
| 25d Skew Norm / 5d Delta | 0.1026 / N/A |
| 25d Call Wing (Spread / OI) | 45.61% / 1120.0 |
| 25d Put Wing (Spread / OI) | 35.05% / 141.0 |
| Risk Note |  | convexity_gate: spread 22.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.13%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 57.65% | 2.21 | 0.6739 | 13.06% | -0.0505 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** MXL rose 29.2% over the 5 sessions to Dec 17. Wells Fargo raised its price target to $78 on Oct 20, 51 days before the move began. Of the 4 firms that published a price target on MXL in the 90 days before the move, 1 had revised upward, 1 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 was 65% above MXL's recorded price of $54.82 (11 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MXL surged to 26% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
