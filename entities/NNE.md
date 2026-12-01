---
ticker: NNE
name: "Nano Nuclear Energy Inc."
pillar: ENERGY_MATERIALS
tier: GOLDEN
net_score: 85.44
quant_composite_score: 92.72
market_cap: 512280313.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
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
- tier/golden
- gate/note_low_liq
wiki_state_hash: 1d6175cc4a1b44cb14b4bbacfd47963d9699efc3f71a330794b71dc0c8b761d1
---

# Nano Nuclear Energy Inc. (NNE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 85.44 / 92.72 |
| Market Cap | $512.3M (Sweet Spot $2B-$80B: No) |
| Price | 9.54 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.155 / 0.073 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7569 / 1.0791 / 0.701 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 53 / 45 |
| 25d Skew Norm / 5d Delta | 0.1686 / N/A |
| 25d Call Wing (Spread / OI) | 114.29% / 334.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 31.0 |
| Risk Note |  | convexity_gate: spread 31.6%; OI 53 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-30 (days: -1, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: URA (0.59%)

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
