---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -68.17
quant_composite_score: 15.92
market_cap: 2298680852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 55.83
s5_dtc: 2.02
s5_pc_vol: 0.222
s5_em_5d_pct: 13.4
s5_div: 0.007
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 84e48fbfe6cbef4f14427e205bc7347c2057c8b7463c0f2bb2911a33d2800430
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -68.17 / 15.92 |
| Market Cap | $2.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.231 / 0.939 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8733 / 1.3830 / 0.631 |
| Primary 0.45d Spread / OI / DTE | 24.49% / 2 / 46 |
| 25d Skew Norm / 5d Delta | 0.0772 / -0.0324 |
| 25d Call Wing (Spread / OI) | 91.67% / 0.0 |
| 25d Put Wing (Spread / OI) | 55.56% / 1.0 |
| Risk Note |  | convexity_gate: spread 24.5%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 12.13 indicates fortress balance sheet, providing liquidity cushion to survive losses and avoid immediate bankruptcy risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 12.13) mitigates distress risk. High cash reserves allow continued operation despite significant losses ($60M net loss, $973M deficit) and high R&D burn ($65M). No immediate solvency threat. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.83% | 2.02 | 0.2218 | 13.4% | 0.0067 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bullish (0.20) while the share price fell 6.3% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 61% above OUST's recorded price of $31.49 (6 analysts)
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bearish (-0.23) while the share price rose 2.5% on Dec 3
<!-- STAGE5_END -->
