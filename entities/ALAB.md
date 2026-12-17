---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 19.43
quant_composite_score: 59.71
market_cap: 32696481835.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 20.73
s5_sv_pct: 36.46
s5_dtc: 1.69
s5_pc_vol: 1.245
s5_em_5d_pct: 13.95
s5_div: -0.231
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/skew_extreme
wiki_state_hash: f9892ff21f86d4345740b89f75c639764ff61874a6f513f05a684eb195f0a646
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.43 / 59.71 |
| Market Cap | $32.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 187.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.547 / 0.380 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8584 / 1.3929 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 25.89% / 357 / 43 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 53.39% / 1.0 |
| Risk Note |  | convexity_gate: spread 25.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.73 | 36.46% | 1.69 | 1.2449 | 13.95% | -0.2308 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.66 was 57% above ALAB's recorded price of $207.41 (23 analysts)
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 98th percentile of its 1-year range (1.24): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALAB price up 10.4% with significantly lower volume (0 vs 4.59M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
