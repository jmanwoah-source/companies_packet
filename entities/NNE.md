---
ticker: NNE
name: "Nano Nuclear Energy Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 83.67
quant_composite_score: 91.83
market_cap: 373549966.0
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
wiki_state_hash: 4e583437d6e5f2a799ff19c1636a0f30cb7809665b76d62d7e62d97763a17816
---

# Nano Nuclear Energy Inc. (NNE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.67 / 91.83 |
| Market Cap | $373.5M (Sweet Spot $2B-$80B: No) |
| Price | 6.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.028 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0134 / 0.8979 / 1.129 |
| Primary 0.45d Spread / OI / DTE | 73.68% / 480 / 32 |
| 25d Skew Norm / 5d Delta | -0.1674 / -0.2641 |
| 25d Call Wing (Spread / OI) | 127.27% / 54.0 |
| 25d Put Wing (Spread / OI) | 90.91% / 14.0 |
| Risk Note |  | convexity_gate: spread 73.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-30 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: URA (0.44%)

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
