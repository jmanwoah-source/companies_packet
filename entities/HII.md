---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 64.42
quant_composite_score: 82.21
market_cap: 12163468540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -36.53
s5_sv_pct: 49.25
s5_dtc: 4.03
s5_pc_vol: 0.13
s5_em_5d_pct: 4.4
s5_div: 0.061
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 7b5145ec228e337b7c58b01ffe3199d9c8d8c7c3fc8974ba0c043030835b1ad7
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.42 / 82.21 |
| Market Cap | $12.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 308.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.711 / 0.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3229 / 0.2662 / 1.213 |
| Primary 0.45d Spread / OI / DTE | 28.86% / 19 / 32 |
| 25d Skew Norm / 5d Delta | -0.0019 / -0.0377 |
| 25d Call Wing (Spread / OI) | 75.00% / 9.0 |
| 25d Put Wing (Spread / OI) | 69.82% / 3.0 |
| Risk Note |  | convexity_gate: spread 28.9%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.02%)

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -36.53 | 49.25% | 4.03 | 0.13 | 4.4% | 0.0607 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 372% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 164% of volume, well above its 20-day avg of 23%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 357% of volume, well above its 20-day avg of 22%

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
