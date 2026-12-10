---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 22.46
quant_composite_score: 61.23
market_cap: 5717568780.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 43.86
s5_dtc: 4.86
s5_pc_vol: 0.404
s5_em_5d_pct: 9.83
s5_div: 0.44
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 8d75691a920649c8d7726ff3542db66352ee38769792588699ca31fda4adcac8
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.46 / 61.23 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.526 / 0.332 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7117 / 0.9745 / 0.730 |
| Primary 0.45d Spread / OI / DTE | 29.21% / 659 / 36 |
| 25d Skew Norm / 5d Delta | 0.0066 / N/A |
| 25d Call Wing (Spread / OI) | 27.03% / 341.0 |
| 25d Put Wing (Spread / OI) | 35.90% / 125.0 |
| Risk Note |  | convexity_gate: spread 29.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.65%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=52 C=85 fin=67 mc=5253226110 kill=5% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 43.86% | 4.86 | 0.4041 | 9.83% | 0.4398 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 58% above ALGM's recorded price of $30.04 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 244% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** ALGM sentiment reads bullish (0.75) while the share price fell 1.2% on Dec 9
<!-- STAGE5_END -->
