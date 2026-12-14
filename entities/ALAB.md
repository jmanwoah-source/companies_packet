---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 29.68
quant_composite_score: 64.84
market_cap: 32696481835.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 46.29
s5_dtc: 1.69
s5_pc_vol: 0.402
s5_em_5d_pct: 13.26
s5_div: -0.146
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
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
wiki_state_hash: 12817caf3c256d31fffd18a2bf19c518b06946e2080c6b35e6e7b498266550be
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.68 / 64.84 |
| Market Cap | $32.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 187.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.621 / 0.361 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0277 / 1.3873 / 0.741 |
| Primary 0.45d Spread / OI / DTE | 24.92% / 1262 / 32 |
| 25d Skew Norm / 5d Delta | -0.0231 / -0.2005 |
| 25d Call Wing (Spread / OI) | 52.23% / 1086.0 |
| 25d Put Wing (Spread / OI) | 34.67% / 1355.0 |
| Risk Note |  | convexity_gate: spread 24.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 46.29% | 1.69 | 0.4015 | 13.26% | -0.1459 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.10 was 80% above ALAB's recorded price of $187.07 (22 analysts)
- **[high] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 100th percentile of its 1-year range (1.82): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALAB price down 6.6% with lower than average volume (3.86M vs 5.54M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
