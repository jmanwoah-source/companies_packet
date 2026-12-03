---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 76.04
quant_composite_score: 88.02
market_cap: 98188592640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.67
s5_sv_pct: 40.99
s5_dtc: 1.91
s5_pc_vol: 0.235
s5_em_5d_pct: 2.82
s5_div: 0.241
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: a9bcdfca35029e7af1982b0dba0c817ed7830115c885620e08c4dac538594ca8
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 76.04 / 88.02 |
| Market Cap | $98.19B (Sweet Spot $2B-$80B: No) |
| Price | 363.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.900 / 0.052 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2240 / 0.2406 / 0.931 |
| Primary 0.45d Spread / OI / DTE | 34.15% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0808 / -0.1607 |
| 25d Call Wing (Spread / OI) | 75.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 76.29% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (9.37%), JEDI (0.76%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No dilution, strong balance sheet, record backlog. Only risk is minor IT segment headwind from gov shutdown/CR, not thesis-breaking. |
| Tribunal Summary | CALL thesis is robust. Q3 '26 results beat, margins expanding. Fortress balance sheet (AltmanZ 4.29). Risks are manageable (govt shutdown impact limited to IT). No dilution or churn. Strong momentum. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.67 | 40.99% | 1.91 | 0.2355 | 2.82% | 0.2412 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]], [[NOC]]

### PRO Anomalies
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 18 mentions (2.4σ above its recent baseline)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 27% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 2nd percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
