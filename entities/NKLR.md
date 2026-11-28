---
ticker: NKLR
name: "Terra Innovatum Global N.V. Ordinary shares"
pillar: ENERGY_MATERIALS
tier: GOLDEN
net_score: 75.03
quant_composite_score: 87.51
market_cap: 218791802.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
tags:
  - pillar/energy_materials
  - etf/ura
  - mcap/small
  - tier/golden
  - gate/note_convexity
wiki_state_hash: 6cf3d577bf4c05de176c3f61cf8329381a16f1e60e96b5f0ee64cee6fb1199d5
---

# Terra Innovatum Global N.V. Ordinary shares (NKLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 75.03 / 87.51 |
| Market Cap | $218.8M (Sweet Spot $2B-$80B: No) |
| Price | 1.98 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.845 / 0.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -12, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: URA (0.06%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 275 chars / No |
| Primary Risk | PiotroskiF=4/9 indicates mixed fundamentals; missing TOC prevents verifying customer concentration or WIP stalls, creating opacity risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 14.65) is offset by weak operational fundamentals (Piotroski 4/9). The inability to parse the 10-K structure hides potential concentration risks, making the CALL setup opaque despite the 'Golden' tier label. |
