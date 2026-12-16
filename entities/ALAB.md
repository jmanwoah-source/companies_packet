---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 37.35
quant_composite_score: 68.67
market_cap: 32696481835.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.83
s5_sv_pct: 50.29
s5_dtc: 1.69
s5_pc_vol: 0.716
s5_em_5d_pct: 13.61
s5_div: -0.161
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: eb51af48cda65eb945cdc32357f091bd9db899d2e341c794ce69742c388b1d5a
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 37.35 / 68.67 |
| Market Cap | $32.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 187.07 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.694 / 0.361 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9971 / 1.3537 / 0.737 |
| Primary 0.45d Spread / OI / DTE | 1.34% / 964 / 30 |
| 25d Skew Norm / 5d Delta | 0.0544 / -0.0215 |
| 25d Call Wing (Spread / OI) | 2.61% / 1147.0 |
| 25d Put Wing (Spread / OI) | 2.68% / 1585.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.91%), SMH (0.83%), QTUM (0.77%)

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.83 | 50.29% | 1.69 | 0.7156 | 13.61% | -0.161 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.66 was 74% above ALAB's recorded price of $187.80 (23 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (0.42) while the share price fell 1.5% on Dec 14
- **[high] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 100th percentile of its 1-year range (1.82): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
