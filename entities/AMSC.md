---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -77.91
quant_composite_score: 11.05
market_cap: 1289389067.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 55.16
s5_dtc: 6.02
s5_pc_vol: 0.258
s5_em_5d_pct: 9.21
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0b3836c24e64eea0365e3295cb63a285fb256d8a9dd29e5be40ab25b35cb7ad6
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.91 / 11.05 |
| Market Cap | $1.29B (Sweet Spot $2B-$80B: No) |
| Price | 26.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.180 / 1.067 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7365 / 0.9798 / 0.752 |
| Primary 0.45d Spread / OI / DTE | 30.93% / 19 / 60 |
| 25d Skew Norm / 5d Delta | 0.1393 / 0.1548 |
| 25d Call Wing (Spread / OI) | 78.79% / 2.0 |
| 25d Put Wing (Spread / OI) | 64.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.9%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.17%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 55.16% | 6.02 | 0.2579 | 9.21% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 91% above AMSC's recorded price of $26.54 (4 analysts)
- **[medium] `price_sentiment_divergence`:** AMSC price up 7.0% with significantly lower volume (0 vs 747.60K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** AMSC price up 5.9% with significantly lower volume (0 vs 749.98K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
