---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 65.8
quant_composite_score: 82.9
market_cap: 103041815680.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.82
s5_sv_pct: 63.91
s5_dtc: 2.65
s5_pc_vol: 0.408
s5_em_5d_pct: 2.68
s5_div: 0.087
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 16352e1fc5fc2f62b42207f3b949773142aaff2ce55d450f1ff6887df012ac02
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.80 / 82.90 |
| Market Cap | $103.04B (Sweet Spot $2B-$80B: No) |
| Price | 381.32 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.823 / 0.152 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2131 / 0.2030 / 1.050 |
| Primary 0.45d Spread / OI / DTE | 17.80% / 341 / 57 |
| 25d Skew Norm / 5d Delta | 0.1624 / -0.0357 |
| 25d Call Wing (Spread / OI) | 45.33% / 68.0 |
| 25d Put Wing (Spread / OI) | 19.13% / 14.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 32, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.82 | 63.91% | 2.65 | 0.4082 | 2.68% | 0.0866 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 33% of volume, well above its 20-day avg of 17%
- **[medium] `volume_drop_anomaly`:** GD shows unusual volume drop: 408.24K vs 1.12M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** GD 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
