---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -74.67
quant_composite_score: 12.66
market_cap: 1223974740.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 62.48
s5_dtc: 4.6
s5_pc_vol: 0.144
s5_em_5d_pct: 10.17
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ef703532c6d20b07de7ec9c8195540f4cd14685dd1be312254d2fadc424981f2
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.67 / 12.66 |
| Market Cap | $1.22B (Sweet Spot $2B-$80B: No) |
| Price | 25.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.210 / 1.031 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7036 / 0.9192 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 50.75% / 509 / 37 |
| 25d Skew Norm / 5d Delta | 0.0456 / N/A |
| 25d Call Wing (Spread / OI) | 35.29% / 480.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 325.0 |
| Risk Note |  | convexity_gate: spread 50.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 62.48% | 4.6 | 0.1442 | 10.17% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 107% above AMSC's recorded price of $24.47 (4 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMSC surged to 211% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** AMSC price up 3.7% with lower than average volume (584.85K vs 826.35K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
