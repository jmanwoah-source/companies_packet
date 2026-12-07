---
ticker: NNE
name: "Nano Nuclear Energy Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 91.96
quant_composite_score: 95.98
market_cap: 462618961.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "UNCOVERED"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5e3473a4568e0e052380fdc050dc9970b58194f4cb48801b69fe5a45916c3273
---

# Nano Nuclear Energy Inc. (NNE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 91.96 / 95.98 |
| Market Cap | $462.6M (Sweet Spot $2B-$80B: No) |
| Price | 8.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.368 / 0.019 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9615 / 1.0029 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 78.26% / 18 / 39 |
| 25d Skew Norm / 5d Delta | -0.0622 / -0.2308 |
| 25d Call Wing (Spread / OI) | 57.14% / 1062.0 |
| 25d Put Wing (Spread / OI) | 80.00% / 73.0 |
| Risk Note |  | convexity_gate: spread 78.3%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-30 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: URA (0.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 7304 chars / No |
| Primary Risk | Pre-revenue stage with non-binding MOUs only. Thin short wing creates gamma risk. High IV (0.82) implies expensive premium. Binary earnings event increases theta decay risk. |
| Tribunal Summary | High-risk CALL: Pre-revenue company relying on speculative MOUs (DOE/UIUC/BEA) with no binding contracts. Thin short wing amplifies downside. High IV makes options expensive. Binary earnings event creates significant theta/volatility risk. Thesis relies on future regulatory approvals and tech maturation, not current fundamentals. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry
- Status: Uncovered in SentiSense PRO.
<!-- STAGE5_END -->
