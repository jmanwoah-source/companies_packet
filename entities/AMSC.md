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
s5_d30: -4.01
s5_sv_pct: 51.05
s5_dtc: 6.02
s5_pc_vol: 0.116
s5_em_5d_pct: 8.87
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 750ff61f3b9e4e065d869a65345ccb17288342a918048748754b0aedcd049304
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
| IV 45d / RV 20d / Vol Ratio | 0.6313 / 0.7684 / 0.822 |
| Primary 0.45d Spread / OI / DTE | 89.86% / 21 / 58 |
| 25d Skew Norm / 5d Delta | 0.0827 / 0.1360 |
| 25d Call Wing (Spread / OI) | 97.44% / 53.0 |
| 25d Put Wing (Spread / OI) | 69.23% / 0.0 |
| Risk Note |  | convexity_gate: spread 89.9%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 51.05% | 6.02 | 0.1162 | 8.87% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 97% above AMSC's recorded price of $25.74 (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-1.00) while the share price rose 0.3% on Dec 18
- **[medium] `price_sentiment_divergence`:** AMSC price up 7.0% with significantly lower volume (0 vs 747.60K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
