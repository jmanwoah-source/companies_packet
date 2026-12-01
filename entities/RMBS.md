---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 79.32
quant_composite_score: 89.66
market_cap: 7861917360.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 32.82
s5_dtc: 2.52
s5_pc_vol: 0.751
s5_em_5d_pct: 11.48
s5_div: 0.404
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: cbb39bc4bf1691b8b45d132d166881f9ce174414aa9b442d23c0817d47e83de8
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 79.32 / 89.66 |
| Market Cap | $7.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 73.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.918 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6749 / 1.1316 / 0.596 |
| Primary 0.45d Spread / OI / DTE | 37.93% / 162 / 46 |
| 25d Skew Norm / 5d Delta | 0.1366 / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 107.0 |
| 25d Put Wing (Spread / OI) | 45.67% / 165.0 |
| Risk Note |  | convexity_gate: spread 37.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7845 chars / No |
| Primary Risk | Clean bull case: Record Q3 results, strong balance sheet (AltmanZ 35.73), no dilution/churn risks. Thin short wing is minor liquidity risk. |
| Tribunal Summary | Thesis holds. Record Q3 execution, fortress balance sheet, and AI tailwinds support CALL. Thin short wing limits upside liquidity but fundamental momentum is strong. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 32.82% | 2.52 | 0.7511 | 11.48% | 0.4042 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $140.57 sits 91% above current price $73.41 for RMBS (7 analysts)
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bearish (-0.67) while the share price rose 6.6% on Nov 27
- **[medium] `price_sentiment_divergence`:** RMBS price up 6.6% with significantly lower volume (561.88K vs 1.24M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
