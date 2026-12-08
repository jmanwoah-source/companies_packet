---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.77
quant_composite_score: 84.38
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
s5_d30: 4.01
s5_sv_pct: 51.99
s5_dtc: 2.72
s5_pc_vol: 3.581
s5_em_5d_pct: 4.74
s5_div: 0.333
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 94a7cce17e5363c64bc74506d594841a87aed8baf30837eeb473143d04d62d1f
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.77 / 84.38 |
| Market Cap | $12.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 315.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.823 / 0.106 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3340 / 0.3446 / 0.969 |
| Primary 0.45d Spread / OI / DTE | 22.03% / 19 / 38 |
| 25d Skew Norm / 5d Delta | -0.0075 / N/A |
| 25d Call Wing (Spread / OI) | 25.74% / 6.0 |
| 25d Put Wing (Spread / OI) | 44.83% / 3.0 |
| Risk Note |  | convexity_gate: spread 22.0%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 51.99% | 2.72 | 3.5814 | 4.74% | 0.3325 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GD]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 357% of volume, well above its 20-day avg of 22%
- **[medium] `options_pc_ratio_extreme`:** HII put/call volume ratio reached the 98th percentile of its 1-year range (3.58): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** HII price down 2.7% with significantly lower volume (0 vs 351.29K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
