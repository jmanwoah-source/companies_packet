---
ticker: LSCC
name: "Lattice Semiconductor Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -24.67
quant_composite_score: 37.66
market_cap: 20484766275.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 71.74
s5_dtc: 2.16
s5_pc_vol: 0.399
s5_em_5d_pct: 10.65
s5_div: 0.078
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f29c606168beea09d5fb5223cb72969176722ab449fe245a7a3c25310576115b
---

# Lattice Semiconductor Corporation (LSCC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.67 / 37.66 |
| Market Cap | $20.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 144.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.474 / 0.688 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7192 / 1.1958 / 0.601 |
| Primary 0.45d Spread / OI / DTE | 21.71% / 403 / 37 |
| 25d Skew Norm / 5d Delta | 0.0730 / N/A |
| 25d Call Wing (Spread / OI) | 38.10% / 227.0 |
| 25d Put Wing (Spread / OI) | 48.15% / 198.0 |
| Risk Note |  | convexity_gate: spread 21.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (3.53%), QTUM (1.43%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2000% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=58 C=55 fin=60 mc=14915990600 kill=20% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 71.74% | 2.16 | 0.3992 | 10.65% | 0.0782 | None |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LSCC surged to 265% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LSCC surged to 242% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** LSCC price down 2.8% with significantly lower volume (0 vs 3.76M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
