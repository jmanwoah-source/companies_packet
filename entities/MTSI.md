---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 6.85
quant_composite_score: 53.42
market_cap: 17380864659.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 34.94
s5_dtc: 1.19
s5_pc_vol: 2.625
s5_em_5d_pct: 10.79
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 7bb1037db826b02b82ea29334746c8123a4564d6143799beadb1e8b9a13ca479
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 6.85 / 53.42 |
| Market Cap | $17.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 226.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.475 / 0.416 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7662 / 1.2140 / 0.631 |
| Primary 0.45d Spread / OI / DTE | 22.84% / 51 / 38 |
| 25d Skew Norm / 5d Delta | 0.1165 / 0.0116 |
| 25d Call Wing (Spread / OI) | 67.72% / 21.0 |
| 25d Put Wing (Spread / OI) | 42.11% / 2.0 |
| Risk Note |  | convexity_gate: spread 22.8%; OI 51 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.45%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 0% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=73 B=58 C=95 fin=78 mc=16112732482 kill=0% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 34.94% | 1.19 | 2.625 | 10.79% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 was 46% above MTSI's recorded price of $219.99 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MTSI surged to 118% of volume, well above its 20-day avg of 12%
- **[medium] `price_sentiment_divergence`:** MTSI price down 2.8% with significantly lower volume (0 vs 1.54M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
