---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.86
quant_composite_score: 84.43
market_cap: 99285702080.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.63
s5_sv_pct: 47.59
s5_dtc: 2.55
s5_pc_vol: 0.326
s5_em_5d_pct: 2.68
s5_div: -0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 93c9b736aa9b1bb5aec4a7b94ea62d1cdc5785f81941ea6dc87448eed4ecb2a0
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.86 / 84.43 |
| Market Cap | $99.29B (Sweet Spot $2B-$80B: No) |
| Price | 367.42 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.844 / 0.125 |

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

- Earnings: 2027-01-27 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.57%), JEDI (0.70%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-11 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 14255 chars / No |
| Primary Risk | Extreme short squeeze pressure (149% vol) and anomalous call skew (0.10 PC ratio) signal crowded long positioning vulnerable to reversal. |
| Tribunal Summary | Despite strong Q3 earnings beat and raised guidance, the setup faces severe risk from extreme short volume (149% of avg) and put/call ratio at 1st percentile (0.10). This indicates a crowded long trade susceptible to sharp reversal, contradicting the bullish call thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.63 | 47.59% | 2.55 | 0.3257 | 2.68% | -0.1749 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** GD price up 2.0% with lower than average volume (846.53K vs 1.15M average, 0.7x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 17 mentions (2.3σ above its recent baseline)
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 16 mentions (2.1σ above its recent baseline)

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
