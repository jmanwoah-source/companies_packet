---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 78.52
quant_composite_score: 89.26
market_cap: 12163468540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 45.47
s5_dtc: 4.03
s5_pc_vol: 0.683
s5_em_5d_pct: 4.26
s5_div: -0.067
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 6e5fe0dc3ee831dce50fde19579af4ca9578f52350781d6d0f753cc58e47a7f4
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.52 / 89.26 |
| Market Cap | $12.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 308.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.950 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3019 / 0.2795 / 1.080 |
| Primary 0.45d Spread / OI / DTE | 45.95% / 4 / 30 |
| 25d Skew Norm / 5d Delta | 0.0523 / 0.0152 |
| 25d Call Wing (Spread / OI) | 61.90% / 29.0 |
| 25d Put Wing (Spread / OI) | 68.04% / 4.0 |
| Risk Note |  | convexity_gate: spread 45.9%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 45.47% | 4.03 | 0.6835 | 4.26% | -0.0672 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.67) while the share price fell 2.6% on Dec 15
- **[medium] `price_sentiment_divergence`:** HII price down 2.6% with significantly lower volume (0 vs 345.05K average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 372% of volume, well above its 20-day avg of 23%

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
