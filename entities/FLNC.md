---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -70.51
quant_composite_score: 14.74
market_cap: 1297396737.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 33.49
s5_sv_pct: 43.74
s5_dtc: 5.78
s5_pc_vol: 1.295
s5_em_5d_pct: 13.54
s5_div: 0.817
s5_wc_mat: 0.707
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 3b4d41f75ed8260b3b58359d635364f148a148109d4dad7b7292ca23062ee1de
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -70.51 / 14.74 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 6.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.078 / 0.824 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.1114 / 0.9436 / 1.178 |
| Primary 0.45d Spread / OI / DTE | 26.67% / 709 / 52 |
| 25d Skew Norm / 5d Delta | -0.0500 / -0.0462 |
| 25d Call Wing (Spread / OI) | 57.14% / 653.0 |
| 25d Put Wing (Spread / OI) | 35.29% / 566.0 |
| Risk Note |  | convexity_gate: spread 26.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-26 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 8748 chars / No |
| Primary Risk | No fortress cash, no backlog growth, weak fundamentals (F=0), interim leadership, and supply chain headwinds confirm bearish thesis. No short-squeeze floor. |
| Tribunal Summary | FLNC exhibits severe distress (Z=1.07, F=0/9) with interim management and supply chain delays. No backlog inflection or cash fortress exists to support a rebound. Bearish thesis stands. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 33.49 | 43.74% | 5.78 | 1.2952 | 13.54% | 0.8167 | 0.707 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** FLNC put/call volume ratio reached the 95th percentile of its 1-year range (1.30): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** FLNC price up 2.1% with significantly lower volume (2.97M vs 7.51M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** FLNC shows unusual volume drop: 2.97M vs 7.51M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
