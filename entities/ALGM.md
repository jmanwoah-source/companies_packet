---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.85
quant_composite_score: 69.92
market_cap: 5717568780.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.63
s5_sv_pct: 42.31
s5_dtc: 3.66
s5_pc_vol: 0.451
s5_em_5d_pct: 10.31
s5_div: 0.437
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 3c4f451613538d113d895aec44c05dfcffa76ddfa4272d53440a01171bad0849
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.85 / 69.92 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.677 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6871 / 0.9702 / 0.708 |
| Primary 0.45d Spread / OI / DTE | 52.94% / 880 / 37 |
| 25d Skew Norm / 5d Delta | 0.0978 / N/A |
| 25d Call Wing (Spread / OI) | 90.00% / 340.0 |
| 25d Put Wing (Spread / OI) | 47.62% / 123.0 |
| Risk Note |  | convexity_gate: spread 52.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.63 | 42.31% | 3.66 | 0.451 | 10.31% | 0.4373 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 62% above ALGM's recorded price of $29.34 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 190% of volume, well above its 20-day avg of 16%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 140% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
