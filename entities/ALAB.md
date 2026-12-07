---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 64.99
quant_composite_score: 82.49
market_cap: 35206352360.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.21
s5_sv_pct: 46.13
s5_dtc: 1.5
s5_pc_vol: 0.515
s5_em_5d_pct: 14.02
s5_div: 0.215
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4bab74903261797eb5f74056a4af2ec72dea2dda8bdb2dafc61ce70b7a1d1bff
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 64.99 / 82.49 |
| Market Cap | $35.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 201.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.973 / 0.314 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9509 / 1.4559 / 0.653 |
| Primary 0.45d Spread / OI / DTE | 35.52% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.0979 / 0.0156 |
| 25d Call Wing (Spread / OI) | 67.87% / 0.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.5%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.05%), SMH (0.89%), QTUM (0.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=58 C=55 fin=78 mc=33085343421 kill=25% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.21 | 46.13% | 1.5 | 0.5155 | 14.02% | 0.2149 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (0.17) while the share price fell 7.2% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 was 68% above ALAB's recorded price of $201.43 (21 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bearish (-0.38) while the share price rose 4.8% on Dec 3
<!-- STAGE5_END -->
