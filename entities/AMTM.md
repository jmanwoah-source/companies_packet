---
ticker: AMTM
name: "Amentum Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 81.28
quant_composite_score: 90.64
market_cap: 6127858624.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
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
wiki_state_hash: 0c4498f2288b66aa7e3f21ac266556bb6fe783a2feba5a488d0cf4e687344de7
---

# Amentum Holdings, Inc. (AMTM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.28 / 90.64 |
| Market Cap | $6.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 25.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.080 / 0.115 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3409 / 0.7249 / 0.470 |
| Primary 0.45d Spread / OI / DTE | 57.78% / 2372 / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 35.29% / 2037.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 57.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (0.82%)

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
