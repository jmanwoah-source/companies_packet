---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 47.49
quant_composite_score: 73.74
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
s5_d30: 8.03
s5_sv_pct: 63.91
s5_dtc: 2.65
s5_pc_vol: 0.408
s5_em_5d_pct: 2.68
s5_div: 0.098
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: dd97d7d12bfd46141c1056c498782bc1f7ab3d896efc4287ac3ce83c0cf27e32
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.49 / 73.74 |
| Market Cap | $103.04B (Sweet Spot $2B-$80B: No) |
| Price | 381.32 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.599 / 0.160 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2273 / 0.1880 / 1.209 |
| Primary 0.45d Spread / OI / DTE | 23.83% / 343 / 53 |
| 25d Skew Norm / 5d Delta | 0.1505 / 0.0351 |
| 25d Call Wing (Spread / OI) | 80.29% / 67.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 17.0 |
| Risk Note |  | convexity_gate: spread 23.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 30, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 63.91% | 2.65 | 0.4082 | 2.68% | 0.0979 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** GD 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 33% of volume, well above its 20-day avg of 17%
- **[medium] `volume_drop_anomaly`:** GD shows unusual volume drop: 408.24K vs 1.12M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
