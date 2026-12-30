---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -70.16
quant_composite_score: 14.92
market_cap: 1227851144.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 47.09
s5_dtc: 6.36
s5_pc_vol: 0.017
s5_em_5d_pct: 8.32
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 431da320b5f6702458f6c2453411cf05129ef5c19aa8e9da894627354035bc9b
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.16 / 14.92 |
| Market Cap | $1.23B (Sweet Spot $2B-$80B: No) |
| Price | 25.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.210 / 0.950 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7414 / 0.6604 / 1.123 |
| Primary 0.45d Spread / OI / DTE | 46.15% / 1 / 51 |
| 25d Skew Norm / 5d Delta | 0.0865 / 0.1275 |
| 25d Call Wing (Spread / OI) | 66.67% / 4.0 |
| 25d Put Wing (Spread / OI) | 52.17% / 0.0 |
| Risk Note |  | convexity_gate: spread 46.2%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 47.09% | 6.36 | 0.0169 | 8.32% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 99% above AMSC's recorded price of $25.49 (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bullish (1.00) while the share price fell 1.2% on Dec 24
- **[medium] `volume_drop_anomaly`:** AMSC shows unusual volume drop: 212.20K vs 623.71K average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
