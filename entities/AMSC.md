---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -55.16
quant_composite_score: 22.42
market_cap: 1227851144.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.26
s5_sv_pct: 41.99
s5_dtc: 6.36
s5_pc_vol: 0.904
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 676a4c0f6117fdf5ba60fa5933b720f01d24eef28dfb49ece741aac75cd830f8
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.16 / 22.42 |
| Market Cap | $1.23B (Sweet Spot $2B-$80B: No) |
| Price | 25.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.161 / 0.689 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7519 / 0.6364 / 1.181 |
| Primary 0.45d Spread / OI / DTE | 52.05% / 1 / 50 |
| 25d Skew Norm / 5d Delta | 0.0966 / N/A |
| 25d Call Wing (Spread / OI) | 105.88% / 4.0 |
| 25d Put Wing (Spread / OI) | 43.14% / 5.0 |
| Risk Note |  | convexity_gate: spread 52.1%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.26 | 41.99% | 6.36 | 0.9041 | 9.01% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 104% above AMSC's recorded price of $24.82 (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bullish (0.50) while the share price fell 2.6% on Dec 30
- **[medium] `price_sentiment_divergence`:** AMSC price down 2.6% with significantly lower volume (0 vs 623.10K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
