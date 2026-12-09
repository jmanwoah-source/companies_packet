---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 72.96
quant_composite_score: 86.48
market_cap: 12417637627.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.68
s5_sv_pct: 56.95
s5_dtc: 2.72
s5_pc_vol: 0.128
s5_em_5d_pct: 4.54
s5_div: 0.317
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f6e28b70c6002b496ffcb0a7ff0d84053e6a2bad2c89f5ebf6507cdc8bc7e2a5
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.96 / 86.48 |
| Market Cap | $12.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 315.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.103 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3299 / 0.2938 / 1.123 |
| Primary 0.45d Spread / OI / DTE | 30.89% / 19 / 37 |
| 25d Skew Norm / 5d Delta | 0.0358 / N/A |
| 25d Call Wing (Spread / OI) | 40.74% / 6.0 |
| 25d Put Wing (Spread / OI) | 45.61% / 3.0 |
| Risk Note |  | convexity_gate: spread 30.9%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.05%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13140 chars / No |
| Customer Concentration | 100.0% |
| Primary Risk | No bull traps. Strong backlog ($86B), raised guidance, margin inflection. AltmanZ 2.94 is acceptable for defense prime. 100% Govt concentration is structural, not a churn risk. |
| Tribunal Summary | Thesis holds. Defense prime with 100% gov revenue is standard. Key risk is political budget cuts, not operational. Q3 results beat, guidance raised, margins improving. AltmanZ 2.94 is safe. Thin short wing is a liquidity risk, not a fundamental kill. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.68 | 56.95% | 2.72 | 0.1278 | 4.54% | 0.3173 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 164% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 357% of volume, well above its 20-day avg of 22%
- **[medium] `options_pc_ratio_extreme`:** HII put/call volume ratio reached the 98th percentile of its 1-year range (3.58): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
