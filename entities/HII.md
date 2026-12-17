---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 58.06
quant_composite_score: 79.03
market_cap: 12163468540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 72.55
s5_dtc: 4.03
s5_pc_vol: 1.31
s5_em_5d_pct: 4.19
s5_div: -0.156
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: cccc01772b7ee7fc7a354350e554d7a470f3c502df87a9998d7fdfc2e1870732
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 58.06 / 79.03 |
| Market Cap | $12.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 308.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.719 / 0.155 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2744 / 0.2802 / 0.979 |
| Primary 0.45d Spread / OI / DTE | 37.04% / 5 / 29 |
| 25d Skew Norm / 5d Delta | 0.2085 / 0.1714 |
| 25d Call Wing (Spread / OI) | 60.87% / 16.0 |
| 25d Put Wing (Spread / OI) | 55.42% / 4.0 |
| Risk Note |  | convexity_gate: spread 37.0%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 72.55% | 4.03 | 1.3095 | 4.19% | -0.1556 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.33) while the share price fell 2.6% on Dec 15
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.67) while the share price fell 2.6% on Dec 15
- **[medium] `price_sentiment_divergence`:** HII price down 2.6% with significantly lower volume (0 vs 345.05K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
