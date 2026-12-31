---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 43.32
quant_composite_score: 71.66
market_cap: 36188627594.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 42.81
s5_sv_pct: 49.41
s5_dtc: 2.15
s5_pc_vol: 1.105
s5_em_5d_pct: 11.62
s5_div: 0.393
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c1a8914455de4af30e969cd6d5584ba1422ed0d7458c97a07cf6dd5497b2ed73
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.32 / 71.66 |
| Market Cap | $36.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 207.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.730 / 0.336 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8810 / 0.9958 / 0.885 |
| Primary 0.45d Spread / OI / DTE | 24.34% / 582 / 50 |
| 25d Skew Norm / 5d Delta | 0.1127 / N/A |
| 25d Call Wing (Spread / OI) | 71.19% / 174.0 |
| 25d Put Wing (Spread / OI) | 26.15% / 24.0 |
| Risk Note |  | convexity_gate: spread 24.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.77%), QTUM (1.20%), SMH (1.04%)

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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 42.81 | 49.41% | 2.15 | 1.1046 | 11.62% | 0.393 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 67% above ALAB's recorded price of $195.03 (24 analysts)
- **[medium] `price_sentiment_divergence`:** ALAB price down 5.3% with significantly lower volume (0 vs 3.83M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 99th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
