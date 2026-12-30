---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 31.18
quant_composite_score: 65.59
market_cap: 36188627594.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.37
s5_sv_pct: 42.86
s5_dtc: 2.15
s5_pc_vol: 0.752
s5_em_5d_pct: 11.27
s5_div: 0.255
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8a97dad2ebaf13b8a4706a535d6598225278fa90a2eea01b7a9121aef2400fd6
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.18 / 65.59 |
| Market Cap | $36.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 207.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.578 / 0.303 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9098 / 1.0051 / 0.905 |
| Primary 0.45d Spread / OI / DTE | 41.60% / 90 / 51 |
| 25d Skew Norm / 5d Delta | 0.0331 / 0.0197 |
| 25d Call Wing (Spread / OI) | 13.17% / 114.0 |
| 25d Put Wing (Spread / OI) | 41.01% / 23.0 |
| Risk Note |  | convexity_gate: spread 41.6%; OI 90 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.37 | 42.86% | 2.15 | 0.7517 | 11.27% | 0.255 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 65% above ALAB's recorded price of $197.75 (24 analysts)
- **[medium] `price_sentiment_divergence`:** ALAB price down 5.3% with significantly lower volume (0 vs 3.83M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 99th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
