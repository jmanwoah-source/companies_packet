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
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.7
s5_sv_pct: 45.83
s5_dtc: 2.15
s5_pc_vol: 1.437
s5_em_5d_pct: 11.34
s5_div: 0.245
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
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
wiki_state_hash: de686d9850e140f50dedd56da8f0bd1b7c7cca0f6a400881edab449c92cba531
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
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.745 / 0.395 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8335 / 1.0112 / 0.824 |
| Primary 0.45d Spread / OI / DTE | 37.04% / 88 / 52 |
| 25d Skew Norm / 5d Delta | 0.0529 / 0.0395 |
| 25d Call Wing (Spread / OI) | 9.47% / 85.0 |
| 25d Put Wing (Spread / OI) | 10.53% / 627.0 |
| Risk Note |  | convexity_gate: spread 37.0%; OI 88 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.7 | 45.83% | 2.15 | 1.4372 | 11.34% | 0.2452 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 56% above ALAB's recorded price of $208.85 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 99th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (1.00) while the share price fell 2.3% on Dec 24
<!-- STAGE5_END -->
