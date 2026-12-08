---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -74.99
quant_composite_score: 12.51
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
s5_d30: -4.01
s5_sv_pct: 55.66
s5_dtc: 4.6
s5_pc_vol: 3.526
s5_em_5d_pct: 10.45
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 8f7d633986bcd75a3dadb4be04631ea56b2626ecd7181b8afdc44ab93fce7752
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.99 / 12.51 |
| Market Cap | $1.22B (Sweet Spot $2B-$80B: No) |
| Price | 25.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.239 / 1.066 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6991 / 0.9539 / 0.733 |
| Primary 0.45d Spread / OI / DTE | 52.31% / 7 / 38 |
| 25d Skew Norm / 5d Delta | 0.0483 / -0.0248 |
| 25d Call Wing (Spread / OI) | 42.86% / 392.0 |
| 25d Put Wing (Spread / OI) | 74.29% / 76.0 |
| Risk Note |  | convexity_gate: spread 52.3%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 55.66% | 4.6 | 3.5255 | 10.45% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 115% above AMSC's recorded price of $23.60 (4 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMSC surged to 172% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** AMSC price down 6.6% with lower than average volume (638.28K vs 834.06K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
