---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -61.04
quant_composite_score: 19.48
market_cap: 1113497210.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 46.39
s5_dtc: 4.6
s5_pc_vol: 0.127
s5_em_5d_pct: 9.49
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_convexity
- signal/retail_crowded
wiki_state_hash: 0ff251c0890fee8e61579c2b826bbfcac715383bf3b56eafc416a74a0f67fc23
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -61.04 / 19.48 |
| Market Cap | $1.11B (Sweet Spot $2B-$80B: No) |
| Price | 22.98 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.206 / 0.809 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 46.39% | 4.6 | 0.1269 | 9.49% | None | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-0.33) while the share price rose 2.6% on Dec 2
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 sat 95% above AMSC's price of $26.00 when this signal was computed (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-0.50) while the share price rose 8.2% on Nov 27
<!-- STAGE5_END -->
