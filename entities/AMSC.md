---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -66.61
quant_composite_score: 16.69
market_cap: 1113497210.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 56.0
s5_dtc: 4.6
s5_pc_vol: 0.334
s5_em_5d_pct: 10.79
s5_div: null
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 9431c158a16ec02849e81cf360d77ee9f18226f2abb5f3eff386601e60a9171c
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -66.61 / 16.69 |
| Market Cap | $1.11B (Sweet Spot $2B-$80B: No) |
| Price | 22.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 0.931 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6727 / 0.9202 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 42.62% / 7 / 46 |
| 25d Skew Norm / 5d Delta | 0.1154 / N/A |
| 25d Call Wing (Spread / OI) | 81.48% / 3.0 |
| 25d Put Wing (Spread / OI) | 47.62% / 1.0 |
| Risk Note |  | convexity_gate: spread 42.6%; OI 7 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 56.0% | 4.6 | 0.3342 | 10.79% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 sits 120% above current price $22.98 for AMSC (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-1.00) while the share price rose 8.2% on Nov 27
- **[medium] `price_sentiment_divergence`:** AMSC price up 8.2% with lower than average volume (481.89K vs 835.30K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
