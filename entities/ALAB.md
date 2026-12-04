---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 70.34
quant_composite_score: 85.17
market_cap: 36151923359.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.2
s5_sv_pct: 37.6
s5_dtc: 1.5
s5_pc_vol: 0.331
s5_em_5d_pct: 13.13
s5_div: 0.043
s5_wc_mat: null
s5_updated: "2026-12-04"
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
wiki_state_hash: 899ec8e4a3e3d9f42df1640aaa41a329087c17bbc3186a767b927d21db5478ce
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 70.34 / 85.17 |
| Market Cap | $36.15B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.074 / 0.331 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9462 / 1.6174 / 0.585 |
| Primary 0.45d Spread / OI / DTE | 42.69% / 1 / 49 |
| 25d Skew Norm / 5d Delta | 0.0416 / -0.2203 |
| 25d Call Wing (Spread / OI) | 94.86% / 1.0 |
| 25d Put Wing (Spread / OI) | 61.04% / 0.0 |
| Risk Note |  | convexity_gate: spread 42.7%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.08%), QTUM (0.87%), SMH (0.87%)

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.2 | 37.6% | 1.5 | 0.3306 | 13.13% | 0.0427 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 was 55% above ALAB's $217.50 price on Dec 4 (21 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bearish (-0.38) while the share price rose 4.8% on Dec 3
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio fell to the 1st percentile of its 1-year range (0.33): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
