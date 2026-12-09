---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 16.69
quant_composite_score: 58.34
market_cap: 35206352360.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.34
s5_sv_pct: 33.53
s5_dtc: 1.5
s5_pc_vol: 0.255
s5_em_5d_pct: 13.95
s5_div: 0.246
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 404288deebb759335fa5968f788ffe91928284a4f71fac3d03b23d54cb6d934f
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.69 / 58.34 |
| Market Cap | $35.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 201.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.621 / 0.477 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9429 / 1.3633 / 0.692 |
| Primary 0.45d Spread / OI / DTE | 11.59% / 862 / 37 |
| 25d Skew Norm / 5d Delta | 0.1774 / 0.1358 |
| 25d Call Wing (Spread / OI) | 31.92% / 1338.0 |
| 25d Put Wing (Spread / OI) | 17.86% / 463.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.34 | 33.53% | 1.5 | 0.2547 | 13.95% | 0.2462 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 was 87% above ALAB's recorded price of $181.20 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALAB surged to 72% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio fell to the 1st percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
