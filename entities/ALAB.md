---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 14.78
quant_composite_score: 57.39
market_cap: 32696481835.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.74
s5_sv_pct: 48.1
s5_dtc: 1.69
s5_pc_vol: 0.823
s5_em_5d_pct: 13.54
s5_div: -0.184
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: afc080041bb5bbb6a2532b9a0021b905e9c18c761cd21123b20309ed4cb7fb50
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.78 / 57.39 |
| Market Cap | $32.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 187.07 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.552 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9770 / 1.3860 / 0.705 |
| Primary 0.45d Spread / OI / DTE | 3.02% / 1225 / 31 |
| 25d Skew Norm / 5d Delta | 0.0775 / 0.0741 |
| 25d Call Wing (Spread / OI) | 3.36% / 1468.0 |
| 25d Put Wing (Spread / OI) | 2.71% / 1329.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.74 | 48.1% | 1.69 | 0.8233 | 13.54% | -0.1839 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (0.42) while the share price fell 1.5% on Dec 14
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.66 was 77% above ALAB's recorded price of $184.34 (23 analysts)
- **[high] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 100th percentile of its 1-year range (1.82): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
