---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 77.17
quant_composite_score: 88.58
market_cap: 99285702080.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 49.81
s5_dtc: 2.55
s5_pc_vol: 0.551
s5_em_5d_pct: 2.75
s5_div: 0.035
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 900a4fced869b96fe711d79362e61ee6943846d29806ab90305074e292f6c81b
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.17 / 88.58 |
| Market Cap | $99.29B (Sweet Spot $2B-$80B: No) |
| Price | 367.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.950 / 0.079 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2228 / 0.2043 / 1.090 |
| Primary 0.45d Spread / OI / DTE | 27.66% / 341 / 58 |
| 25d Skew Norm / 5d Delta | 0.1154 / -0.0827 |
| 25d Call Wing (Spread / OI) | 78.95% / 66.0 |
| 25d Put Wing (Spread / OI) | 42.52% / 14.0 |
| Risk Note |  | convexity_gate: spread 27.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 49.81% | 2.55 | 0.5508 | 2.75% | 0.035 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** GD price up 2.0% with lower than average volume (846.53K vs 1.15M average, 0.7x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 17 mentions (2.3σ above its recent baseline)
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 16 mentions (2.1σ above its recent baseline)

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
