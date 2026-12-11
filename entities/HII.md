---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 75.66
quant_composite_score: 87.83
market_cap: 12417637627.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 60.72
s5_dtc: 4.03
s5_pc_vol: 0.112
s5_em_5d_pct: 4.61
s5_div: 0.01
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: bfee131e48a4c8f470d0c7296d936b9791c048ddb2a21183f3fa47b02ff36229
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.66 / 87.83 |
| Market Cap | $12.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 315.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.940 / 0.100 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3074 / 0.2741 / 1.121 |
| Primary 0.45d Spread / OI / DTE | 37.89% / 19 / 35 |
| 25d Skew Norm / 5d Delta | 0.0371 / N/A |
| 25d Call Wing (Spread / OI) | 81.08% / 9.0 |
| 25d Put Wing (Spread / OI) | 99.47% / 3.0 |
| Risk Note |  | convexity_gate: spread 37.9%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 60.72% | 4.03 | 0.1119 | 4.61% | 0.0101 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GD]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 372% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 164% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 357% of volume, well above its 20-day avg of 22%

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
