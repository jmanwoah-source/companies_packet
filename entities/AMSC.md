---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -71.0
quant_composite_score: 14.5
market_cap: 1227851144.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 43.21
s5_dtc: 6.36
s5_pc_vol: 1.238
s5_em_5d_pct: 8.39
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5bfd31db8121aba848dade525bd851ff61c3d25560daf73034c43c95af50c75d
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.00 / 14.50 |
| Market Cap | $1.23B (Sweet Spot $2B-$80B: No) |
| Price | 25.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.142 / 0.896 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7504 / 0.7196 / 1.043 |
| Primary 0.45d Spread / OI / DTE | 46.51% / 0 / 53 |
| 25d Skew Norm / 5d Delta | 0.0634 / -0.0193 |
| 25d Call Wing (Spread / OI) | 85.71% / 53.0 |
| 25d Put Wing (Spread / OI) | 50.85% / 0.0 |
| Risk Note |  | convexity_gate: spread 46.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 43.21% | 6.36 | 1.2381 | 8.39% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bullish (1.00) while the share price fell 1.2% on Dec 24
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 100% above AMSC's recorded price of $25.34 (4 analysts)
- **[medium] `volume_drop_anomaly`:** AMSC shows unusual volume drop: 212.20K vs 623.71K average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
