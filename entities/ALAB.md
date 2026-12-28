---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 38.94
quant_composite_score: 69.47
market_cap: 36188627594.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 36.62
s5_dtc: 2.15
s5_pc_vol: 0.582
s5_em_5d_pct: 10.72
s5_div: 0.177
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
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
wiki_state_hash: accd60d3e2866a80fdd65799a6d16932308aa24adbda56c70e70030f18bacb06
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.94 / 69.47 |
| Market Cap | $36.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 207.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.745 / 0.395 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8477 / 1.0529 / 0.805 |
| Primary 0.45d Spread / OI / DTE | 26.86% / 148 / 53 |
| 25d Skew Norm / 5d Delta | 0.0783 / 0.0261 |
| 25d Call Wing (Spread / OI) | 55.23% / 49.0 |
| 25d Put Wing (Spread / OI) | 46.46% / 32.0 |
| Risk Note |  | convexity_gate: spread 26.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 43, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 36.62% | 2.15 | 0.5821 | 10.72% | 0.177 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 57% above ALAB's recorded price of $207.05 (24 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (1.00) while the share price fell 2.3% on Dec 24
- **[medium] `price_sentiment_divergence`:** ALAB price down 2.3% with significantly lower volume (1.39M vs 4.16M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
