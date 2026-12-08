---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 22.12
quant_composite_score: 61.06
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
s5_d30: -18.64
s5_sv_pct: 51.55
s5_dtc: 3.66
s5_pc_vol: 0.256
s5_em_5d_pct: 10.31
s5_div: 0.406
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: c17a5ebd8421c20be57a89582bc13c5d6056c18abb14ced41673ddee82259bce
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.12 / 61.06 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.520 / 0.329 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7450 / 1.0138 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 44.78% / 880 / 38 |
| 25d Skew Norm / 5d Delta | 0.0619 / -0.0065 |
| 25d Call Wing (Spread / OI) | 94.74% / 339.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 123.0 |
| Risk Note |  | convexity_gate: spread 44.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 51.55% | 3.66 | 0.2556 | 10.31% | 0.4059 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 63% above ALGM's recorded price of $29.12 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 140% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** ALGM price down 5.0% with lower than average volume (1.43M vs 2.58M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
