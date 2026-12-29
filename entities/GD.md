---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 58.14
quant_composite_score: 79.07
market_cap: 103041815680.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.54
s5_sv_pct: 50.74
s5_dtc: 2.65
s5_pc_vol: 0.455
s5_em_5d_pct: 3.3
s5_div: -0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ebff2420445e17d54e371ba6c0ccaffb0d495db7ce1997e0228503a8d7a19677
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 58.14 / 79.07 |
| Market Cap | $103.04B (Sweet Spot $2B-$80B: No) |
| Price | 381.32 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.649 / 0.084 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2276 / 0.1874 / 1.214 |
| Primary 0.45d Spread / OI / DTE | 21.05% / 344 / 52 |
| 25d Skew Norm / 5d Delta | 0.0703 / -0.0921 |
| 25d Call Wing (Spread / OI) | 50.60% / 68.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 18.0 |
| Risk Note |  | convexity_gate: spread 21.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 29, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.54%), JEDI (0.71%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-11 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 14255 chars / No |
| Primary Risk | Extreme short squeeze pressure (149% vol) and anomalous call skew (0.10 PC ratio) signal crowded long positioning vulnerable to reversal. |
| Tribunal Summary | Despite strong Q3 earnings beat and raised guidance, the setup faces severe risk from extreme short volume (149% of avg) and put/call ratio at 1st percentile (0.10). This indicates a crowded long trade susceptible to sharp reversal, contradicting the bullish call thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.54 | 50.74% | 2.65 | 0.4548 | 3.3% | -0.0421 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 33% of volume, well above its 20-day avg of 17%
- **[medium] `options_skew_extreme`:** GD 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** GD shows unusual volume drop: 408.24K vs 1.12M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
