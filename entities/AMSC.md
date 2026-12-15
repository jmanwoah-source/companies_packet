---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -77.66
quant_composite_score: 11.17
market_cap: 1161709992.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 55.51
s5_dtc: 6.02
s5_pc_vol: 0.411
s5_em_5d_pct: 9.9
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: e8874e0c2f4fb7ec6d3e511473fbabc0467d70cf2ba537b1a93390f50e3ff9f2
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.66 / 11.17 |
| Market Cap | $1.16B (Sweet Spot $2B-$80B: No) |
| Price | 23.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.211 / 1.092 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7246 / 0.9702 / 0.747 |
| Primary 0.45d Spread / OI / DTE | 61.82% / 514 / 31 |
| 25d Skew Norm / 5d Delta | 0.0380 / 0.0640 |
| 25d Call Wing (Spread / OI) | 100.00% / 509.0 |
| 25d Put Wing (Spread / OI) | 78.79% / 76.0 |
| Risk Note |  | convexity_gate: spread 61.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.51% | 6.02 | 0.4108 | 9.9% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 115% above AMSC's recorded price of $23.55 (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-0.33) while the share price rose 3.8% on Dec 9
- **[medium] `price_sentiment_divergence`:** AMSC price down 8.1% with lower than average volume (565.87K vs 839.34K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
