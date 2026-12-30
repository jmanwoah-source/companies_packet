---
ticker: AMTM
name: "Amentum Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 57.48
quant_composite_score: 78.74
market_cap: 6096070051.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "UNCOVERED"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ad92be86c308228030173d05e5b9f051b74798e254f6e3d66522e4d76b236f66
---

# Amentum Holdings, Inc. (AMTM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.48 / 78.74 |
| Market Cap | $6.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.93 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.599 / 0.042 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4837 / 0.3126 / 1.547 |
| Primary 0.45d Spread / OI / DTE | 36.07% / 13 / 51 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 18.18% / 38.0 |
| Risk Note |  | convexity_gate: spread 36.1%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | AltmanZ 2.08 is GREY_ZONE, not FORTRESS. While fundamentals are strong (Piotroski 8/9), the leverage and Z-score suggest moderate financial fragility risk for a long call. |
| Tribunal Summary | Strong operational execution and margin expansion support the bull case. However, the AltmanZ score of 2.08 places the company in a grey zone for balance sheet fortress status, creating a non-trivial risk of thesis failure if liquidity tightens or leverage targets are missed. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry
- Status: Uncovered in SentiSense PRO.
<!-- STAGE5_END -->
