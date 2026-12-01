---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 44.87
quant_composite_score: 72.44
market_cap: 36151923359.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 17.8
s5_sv_pct: 40.49
s5_dtc: 1.5
s5_pc_vol: 1.11
s5_em_5d_pct: 13.33
s5_div: 0.023
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: b1a414deb307c28b444bc59696f631a5d70c88d8520163517c2f4cf195d6276e
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 44.87 / 72.44 |
| Market Cap | $36.15B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.84 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.787 / 0.376 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8904 / 1.6328 / 0.545 |
| Primary 0.45d Spread / OI / DTE | 6.42% / 1456 / 45 |
| 25d Skew Norm / 5d Delta | 0.0487 / N/A |
| 25d Call Wing (Spread / OI) | 17.57% / 1370.0 |
| 25d Put Wing (Spread / OI) | 13.20% / 521.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.8 | 40.49% | 1.5 | 1.1101 | 13.33% | 0.0234 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 sits 54% above current price $219.25 for ALAB (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 97th percentile of its 1-year range (1.11): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_3std_deviation`:** ALAB Sentiment is significantly above, 3.4 standard deviations above baseline (current: 1.00, baseline: 0.11)
<!-- STAGE5_END -->
