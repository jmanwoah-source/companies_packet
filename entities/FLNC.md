---
ticker: FLNC
name: "Fluence Energy, Inc."
pillar: ENERGY_MATERIALS
tier: MIRAGE_SHORT
net_score: -80.03
quant_composite_score: 9.98
market_cap: 1297396737.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.7
s5_sv_pct: 46.99
s5_dtc: 5.78
s5_pc_vol: 0.223
s5_em_5d_pct: 13.54
s5_div: 0.729
s5_wc_mat: 0.707
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/mirage_short
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 6bdd41f4f0c4b0a68a1ec9bb3a0a1040ddc47172d7bfee7a8f6aae71a35bfc10
---

# Fluence Energy, Inc. (FLNC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -80.03 / 9.98 |
| Market Cap | $1.30B (Sweet Spot $2B-$80B: No) |
| Price | 6.45 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.108 / 1.043 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1595 / 1.0792 / 1.074 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 703 / 57 |
| 25d Skew Norm / 5d Delta | -0.0038 / -0.0336 |
| 25d Call Wing (Spread / OI) | 10.53% / 643.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 543.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 39, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.7 | 46.99% | 5.78 | 0.2225 | 13.54% | 0.7292 | 0.707 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** FLNC price up 2.1% with significantly lower volume (2.97M vs 7.51M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** FLNC shows unusual volume drop: 2.97M vs 7.51M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** FLNC price up 4.1% with significantly lower volume (0 vs 7.85M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.707)
- [MODIFIED] We have experienced, and may continue to experience, manufacturing delays, supply chain disruptions, quality issues, and production constraints that have adversely affected, and may continue to advers
- [MODIFIED] •the imposition of additional trade legislation or regulations and additional duties, tariffs, and other charges on imports and exports; •changes to the interpretation or enforcement priorities of exi
<!-- STAGE5_END -->
