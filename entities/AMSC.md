---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -73.37
quant_composite_score: 13.32
market_cap: 1113497210.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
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
- gate/approved
- liquidity/normal
wiki_state_hash: bdd3837e2a89e5a9fa0288e7bafe44ef5bb5f2fd89b00cc233e29b44b9506400
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -73.37 / 13.32 |
| Market Cap | $1.11B (Sweet Spot $2B-$80B: No) |
| Price | 22.98 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.183 / 0.979 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7207 / 0.9202 / 0.783 |
| Primary 0.45d Spread / OI / DTE | 10.75% / 324 / 48 |
| 25d Skew Norm / 5d Delta | 0.1553 / N/A |
| 25d Call Wing (Spread / OI) | 113.04% / 2.0 |
| 25d Put Wing (Spread / OI) | 31.11% / 263.0 |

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
